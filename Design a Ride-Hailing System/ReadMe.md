Question: Design a Ride-Hailing System (Uber/Ola)

-------------------------------------------------------------------------------------------------------

Mini brief: Match drivers to riders in real-time, track locations, handle surge pricing.

-------------------------------------------------------------------------------------------------------

System Design topics: Geo-indexing, real-time matching, pub-sub, distributed state.

-------------------------------------------------------------------------------------------------------

Architecture topics: Event-driven, stateless vs stateful services, horizontal scaling.

-------------------------------------------------------------------------------------------------------

Java skills to use: Spring Boot + Kafka, Redis GEO, JPA/Postgres.

-------------------------------------------------------------------------------------------------------

JS/TS skills to use: Socket.IO, Redis GEO, Kafka, MongoDB geospatial queries.

-------------------------------------------------------------------------------------------------------

High-Level Design (HLD)
•	Components: Location service, Matching engine, Trip service, Payment service
•	Flow:
1.	Rider requests ride → location broadcast
2.	Matching engine assigns driver
3.	Trip updates sent via WebSocket
•	Scaling: Partition by city/region, horizontal service instances, caching hot data

-------------------------------------------------------------------------------------------------------

Low-Level Design (LLD)
DB Schema:
CREATE TABLE trips (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  rider_id BIGINT,
  driver_id BIGINT,
  status VARCHAR(20),
  start_location POINT,
  end_location POINT,
  start_time TIMESTAMP,
  end_time TIMESTAMP
);
Java Classes:
class TripService {
    Trip requestTrip(Rider rider, Location location);
    void updateTripStatus(Long tripId, String status);
}

@Entity
class Trip {
    Long id;
    Long riderId;
    Long driverId;
    String status;
    Point startLocation;
    Point endLocation;
    LocalDateTime startTime;
    LocalDateTime endTime;
}
Node/TS Classes:
class TripService {
    async requestTrip(riderId: number, location: Location) {}
    async updateTripStatus(tripId: number, status: string) {}
}

interface Trip {
    id: number;
    riderId: number;
    driverId: number;
    status: string;
    startLocation: { lat: number, lng: number };
    endLocation: { lat: number, lng: number };
    startTime: Date;
    endTime: Date;
}
API Endpoints:
•	POST /trip/request → request a ride
•	POST /trip/:id/status → update trip
•	GET /trip/:id → get trip info
Design Patterns: Observer (real-time updates), Singleton (location manager), Repository

-------------------------------------------------------------------------------------------------------