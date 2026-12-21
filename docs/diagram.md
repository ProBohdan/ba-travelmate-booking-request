# Feature: Hotel Search Module
## Use Case: Search and Filter Hotels with Optional Child Ages

The diagram illustrates the interaction between the Client, TravelMate_Server, and Hotels_DB during a hotel search flow. It covers submitting search criteria (destination, dates, default 2 adults / 0 children / 1 room with optional child ages), applying filters and sorting, and returning matching hotel options.

```mermaid
sequenceDiagram
    autonumber
    participant Client
    participant TravelMate_Server
    participant Hotels_DB

    Client->>+TravelMate_Server: Search hotels (destination, dates, guests, optional child ages)
    TravelMate_Server->>+Hotels_DB: Query hotels & real-time availability
    Hotels_DB-->>-TravelMate_Server: Matching hotels & pricing
    TravelMate_Server-->>-Client: Return hotel list (default occupancy applied if not specified)

    opt Apply filters or sorting
        Client->>+TravelMate_Server: Filter & sort results (price, rating, amenities)
        TravelMate_Server->>+Hotels_DB: Re-query with filter/sort params
        Hotels_DB-->>-TravelMate_Server: Filtered & sorted list
        TravelMate_Server-->>-Client: Updated hotel results
    end
```
