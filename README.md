# system-design-interview-preparation

# Design a Ticket Booking System (BookMyShow / District)
 
An online platform that lets users search for movies and events, view event details and seat availability, and book tickets.
 
This document covers the requirements, API design, high-level architecture, and two low-level design approaches, with trade-offs for each.
 
---
 
## Table of Contents
 
1. [Problem Statement](#problem-statement)
2. [Requirements](#requirements)
3. [Core Entities](#core-entities)
4. [API Design](#api-design)
5. [High-Level Design](#high-level-design)
6. [Low-Level Design](#low-level-design)
7. [Database Selection](#database-selection)
8. [Seat Reservation Lifecycle](#seat-reservation-lifecycle)
9. [Handling Traffic Spikes](#handling-traffic-spikes)
10. [Trade-offs](#trade-offs)
 
---
 
## Problem Statement
 
Design an online ticket booking platform, similar to BookMyShow or District, that allows users to purchase tickets for movies, concerts, and other events.
 
## Requirements
 
### Functional
 
- Users can search for events by **title, location, and date**.
- Users can view event details, including **seats, description, and metadata**.
- Users can **book tickets** for events.
 
### Non-Functional
 
- **Scale:** 100M daily active users (DAU).
- **CAP trade-off:**
  - **High availability** for searching events and browsing details.
  - **High consistency** for seat booking, so two users never book the same seat for the same event.
 
## Core Entities
 
- **User:** the person booking tickets.
- **Event:** a movie or concert.
- **Venue:** the hall or location where an event takes place.
- **Ticket:** a seat reserved or booked by a user for an event.
 
## API Design
 
### Search events
 
```http
GET /v1/search?q={searchTerm}&location={location}&date={date}
```
 
Returns a paginated `List<EventId>`.
 
### Get event details
 
```http
GET /v1/event/{eventId}
```
 
Returns event details, venue location, and `seats[]`.
 
### Reserve seats
 
```http
POST /v1/booking/reserve
Header: X-User-Id: <userId>
 
{
  "seats": ["A1", "A2"]
}
```
 
### Confirm booking
 
```http
POST /v1/booking/confirm
Header: X-User-Id: <userId>
 
{
  "bookingId": "...",
  "paymentDetails": { ... }
}
```
 
> **Design note:** The user ID is sent in a header, not the request body. It's needed to map a user to their bookings, and keeping it in a header (usually derived from an auth token) prevents clients from spoofing it in the payload.
 
## High-Level Design
 
```mermaid
flowchart LR
    C[Clients] --> GW[API Gateway<br/>Auth · Rate Limiter · Routing]
    GW --> SS[Search Service]
    GW --> ES[Event Service]
    GW --> BS[Booking Service]
    SS --> EL[(Elasticsearch)]
    ES --> CA[(Cassandra)]
    BS --> DB[(MySQL / PostgreSQL)]
    CA -. CDC .-> EL
```
 
**Components:**
 
- **API Gateway:** handles authentication, rate limiting, and routing to backend services.
- **Search Service:** serves event search queries from Elasticsearch.
- **Event Service:** serves event details and seat information.
- **Booking Service:** manages seat reservation and booking confirmation.
- **Elasticsearch:** a search index populated from Cassandra through Change Data Capture (CDC).
 
## Low-Level Design
 
### Approach 1: Direct service-to-database
 
```mermaid
flowchart LR
    C[Clients] --> GW[API Gateway]
    GW --> SS[Search Service]
    GW --> ES[Event Service]
    GW --> BS[Booking Service]
    SS --> EL[(Elasticsearch)]
    ES --> CA[(Cassandra)]
    CA -. CDC .-> EL
    BS --> MY[(MySQL / PostgreSQL)]
    BS --> PG[Payment Gateway]
    CRON[CRON Job] --> MY
    CRON --> CA
```
 
**Flow:**
 
1. The **Search Service** queries Elasticsearch for matching event IDs.
2. The **Event Service** reads event and seat data from Cassandra.
3. Changes in Cassandra are streamed to Elasticsearch through **CDC**, keeping search in sync.
4. The **Booking Service** reserves seats in MySQL/PostgreSQL and calls the **Payment Gateway**.
5. A **CRON job** releases seats whose reservations have expired.
 
**Data models:**
 
```text
Event
  - eventId
  - venue
  - artistId
  - name
  - description
  - seats[]
 
Movie
  - title
  - id
  - actors[]
  - seats[]
```
 
### Approach 2: Queue-based traffic handling
 
```mermaid
flowchart LR
    C[Clients] --> GW[API Gateway]
    GW --> SS[Search Service]
    GW --> ES[Event Service]
    GW --> BS[Booking Service]
    GW --> KF[Kafka]
    KF --> BS
    SS --> EL[(Elasticsearch)]
    ES --> CA[(Cassandra)]
    CA -. CDC .-> EL
    BS --> MY[(MySQL / PostgreSQL)]
    BS --> RD[(Redis Cluster)]
    BS --> PG[Payment Gateway]
```
 
**Changes from Approach 1:**
 
- **Kafka** queues booking requests during traffic spikes. Each waiting user receives a queue number. When their number comes up, their request goes to the Booking Service, and then to the Payment Service.
- **Redis cluster** is used by the Booking Service. Its exact role isn't labeled in the diagram, but it's most likely used for short-lived seat holds and fast lookups.
 
## Database Selection
 
| Data | Database | Reason |
|---|---|---|
| Bookings, payments | MySQL / PostgreSQL | Transactions and strong consistency are required for money and seat assignment. |
| Event metadata and seat data | Cassandra | Highly available NoSQL store. Suited to the AP side of the CAP trade-off for event data at scale. |
| Search | Elasticsearch | Cassandra is write-optimized and poor at flexible reads, so Elasticsearch handles search queries. |
 
## Seat Reservation Lifecycle
 
1. A user selects seats and calls `/v1/booking/reserve`.
2. The seats move to a **reserved** state for **10 minutes**.
3. If payment is confirmed within 10 minutes, the seats move to **booked**.
4. If payment isn't initiated or completed in time, a **scheduled job** releases the seats back to **available**.
 
> **Note:** A scheduled job should be used to release expired holds. A job that never releases seats would lock them permanently.
 
## Handling Traffic Spikes
 
For high-demand releases, when many users try to book the same show at once:
 
- Requests are placed into a **Kafka** queue.
- Users get a queue position and are processed in order.
- The Booking Service handles one request at a time per show, which limits contention on seats.
- The flow is **queue → booking → payment**.
 
## Trade-offs
 
| Decision | Benefit | Cost |
|---|---|---|
| CDC into Elasticsearch | Fast, flexible search without loading Cassandra | Search results may lag behind the source by a short time. |
| Cassandra for event data | High availability and horizontal scaling | Limited query flexibility; relies on Elasticsearch for search. |
| Relational DB for bookings | Strong consistency and transactions | Harder to scale writes than NoSQL. |
| Kafka queue (Approach 2) | Smooths spikes and protects downstream services | Adds latency for users waiting in the queue and extra operational complexity. |
| Seat hold timeout (10 min) | Prevents seats from being locked indefinitely | Users may lose a held seat if they're slow to pay. |
 
## Possible Follow-ups
 
- Seat locking strategy under concurrency (optimistic vs. pessimistic locking, or Redis-based distributed locks).
- Handling payment failures and idempotent confirmations.
- Multi-region deployment and data locality.
- Caching strategy for popular events.
- Notifications and ticket delivery.
 
