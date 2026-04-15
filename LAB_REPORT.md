# LAB REPORT: SE 3006 - Lab 02
## Refactoring to a Modular Monolith
### 1. Project Overview
In this laboratory session, the Layered Architecture developed in Lab 01 was refactored into a Modular Monolith. The primary objective was to eliminate tight coupling between modules and implement the Information Hiding principle. The system was successfully divided into two distinct vertical business domains: catalog and orders.

### 2. Applied Architectural Principles
The following architectural rules were strictly followed during implementation:

Encapsulation (Information Hiding): Internal components such as Product, ProductRepository, and CatalogServiceImpl were set to package-private (default) access to hide them from external modules.

Loose Coupling: The orders module interacts with the catalog module exclusively through the public CatalogService interface, ensuring it has no knowledge of the internal data structures or logic.

Dependency Injection: Dependencies were injected via constructors rather than being instantiated directly within the services.

Factory Pattern: CatalogFactory and OrdersFactory were implemented to wire internal dependencies and export only the necessary public APIs to the outside world.

### 3. Implementation Summary
Task 1 & 2: Catalog Module (The Provider)
Internal Logic: Implemented findById and save within the ProductRepository.

Service Layer: Developed checkAndReduceStock in CatalogServiceImpl to handle business rules regarding inventory.

The Exporter: Configured CatalogFactory to instantiate the hidden repository and service, returning only the public CatalogService interface.

Task 3 & 4: Orders Module (The Consumer)
Service Integration: OrderService was designed to take CatalogService as a dependency. It successfully calls checkAndReduceStock without accessing the catalog's internal repository.

Controller Logic: OrderController was implemented to handle requests and manage exceptions using try-catch blocks.

Wiring: OrdersFactory was used to assemble the OrderRepository, OrderService, and OrderController.

Task 5: Main Bootstrapping
The system was initialized in Main.java by first creating the Catalog module and then passing its service to the Orders module factory. This verified the end-to-end functionality of the modular communication.

### 4. Conclusion
The refactoring process demonstrated that by using interfaces and proper access modifiers, we can create independent modules within a single codebase. This architecture ensures that changes within the catalog internal logic do not break the orders module, leading to a more maintainable and scalable system.