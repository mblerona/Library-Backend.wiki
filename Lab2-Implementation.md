# Overview

This lab extends the base application with advanced querying, performance optimizations, database views, and event-driven features.

#   1. Pagination, Sorting & Filtering

Implemented flexible book listing with:

* Pagination (page, size)
* Sorting (by name, createdAt)
* Filtering:
* category
* state
* author
* availability (availableCopies > 0)

Returned results use DTOs instead of full entities.

#  2. Projections

Defined projection interfaces for optimized data retrieval:

* Short Projection
* id, name, category, state, availableCopies
* Detailed Projection
* id, name, category, state, availableCopies
* author full name
* author country

At least one endpoint returns data using projections.

#  3. EntityGraph Optimization

Used @EntityGraph to fetch:

* Book → Author → Country

* This avoids the N+1 query problem and reduces unnecessary SQL queries.

#  4. Database View

Created a database view via Flyway that provides:

* book info
* author full name
* country

Implemented:

* read-only model / projection
* endpoint to fetch view data
#  5. Materialized View

Created a materialized view for aggregated statistics:

* category
* total books
* total available copies
* number of BAD condition books

Exposed via API endpoint.

#  6. Scheduled Refresh
* Implemented @Scheduled task
* Periodically refreshes materialized view
* Logs start and end of refresh
#  7. Event Handling (Book Renting)

When a book is rented:

* Event is published
* Listener processes the event

Implemented:

* logging rental activity
* handling business logic after rent
 # 8. Listener for Unavailable Books

* When availableCopies = 0:

* System detects unavailable book
* Logs or records this state
#  9. Activity Tracking

Implemented activity logging system:

* id
* book name
* timestamp
* event type

**Populated via event listener.**

### Supports:

* pagination endpoint for viewing logs
#  10. Swagger Documentation

Swagger UI demonstrates:

* pagination & filtering
* projection-based endpoints
* database view endpoint
* materialized view endpoint
* event handling flow
# Additional Improvements (additional Requirements)
### Soft Delete (Custom Enhancement)
* Implemented soft delete for books (flag field)
* Deleted books are not physically removed from the database
* Queries exclude soft-deleted records
* Improves data integrity and auditability
### Key Concepts Learned
* Pagination & dynamic filtering
* DTO vs Projection
* EntityGraph optimization
* Database views vs materialized views
* Event-driven architecture in Spring
* Scheduled tasks
* Soft delete strategy