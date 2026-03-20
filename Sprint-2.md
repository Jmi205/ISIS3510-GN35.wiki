# 1. Business Questions
## Overview

For Sprint 2, Swappio focuses on business questions related to nearby discovery, contextual filtering, personalization, and user behavior analysis. These business questions were defined in Sprint 1 and remain aligned with the app’s value proposition, which combines trust, convenience, sustainability, and location based decision support.

## 1.2 Implemented / Planned Business Questions
| ID | Business Question | Type | Included in Sprint 1? | Justification / Rationale | Status | Owner | Evidence |
|----|-------------------|------|------------------------|---------------------------|--------|-------|----------|

## 1.3 Feedback Adjustments

## 1.4 Relationship Between Business Questions and the Solution


The business questions defined for Swappio are directly reflected in the design and functionality of the application.

Questions related to user interaction, such as which items users engage with the most, led to the implementation of activity tracking, notifications, and messaging systems. These features allow us to observe and analyze how users behave within the platform.

Questions about location and context influenced the integration of location-based discovery and drop-off maps. These features ensure that the application adapts to the user’s environment and supports real-world decision-making.

Questions focused on user preferences and personalization resulted in features such as favorites and adaptive marketplace content. The system prioritizes items based on user interactions, improving relevance and engagement.

Finally, questions about engagement and feature usage guided the design of elements like the “Trending” section and interaction-driven UI components.

Overall, every feature in Swappio is supported by a clear business question, ensuring that the solution is not based on assumptions but on measurable objectives aligned with the app’s value proposition of trust, convenience, and sustainability.

# 2. Analytics Pipeline

## 2.1 Analytics Engine


The analytics engine in Swappio is responsible for transforming raw user interaction data into meaningful insights that support decision-making.

The system collects data from various user actions within the app, including item views, likes, favorites, messages, purchases, and navigation behavior. This data reflects how users interact with the platform in real time.

Once collected, the data is processed and aggregated to identify patterns and trends. These insights are then used to answer business questions related to user engagement, feature effectiveness, and behavioral patterns.

The analytics engine plays a key role in enabling continuous improvement, allowing the system to evolve based on actual user behavior rather than assumptions.
## 2.2 Analytics Pipeline Diagram

# 3. Architectural design

## 3.1 High-Level Architecture Diagram

## 3.2 Architectural Components


Swappio is composed of several key components that work together to deliver the full functionality of the system.

The mobile application acts as the frontend, providing the user interface and capturing user interactions.

The API layer facilitates communication between the mobile app and backend services.

The backend services handle the core business logic, including user management, item listings, transactions, and messaging.

The database stores all persistent data, such as user information, items, interactions, and transaction history.

Finally, the analytics engine processes the collected data to generate insights that improve the system over time.

Each component has a clear responsibility, which supports modularity and simplifies system evolution.
## 3.3 Architectural Styles

### Kotlin 

#### 1. Layered Architecture
This divides the code in different layers, the presentation one, the domain (business) and data layer. 

---

Swappio follows a combination of architectural styles that support scalability and clarity.

The system uses a client-server architecture, where the mobile application communicates with backend services to retrieve and update data.

It also follows a layered architecture, separating the presentation layer, business logic, and data management. This separation improves maintainability and allows each layer to evolve independently.

Additionally, the system incorporates event-driven elements, where user interactions trigger processes such as analytics updates and notifications.

These architectural styles ensure a robust and adaptable system design.

## 3.5 Architectural Patterns

### Kotlin 

#### 1. Clean Architecture
This proposes that our app should not relay the business rules on the UI or the Data Base, this should be an independent component.

#### 2. MVVM (Model - View - ViewModel)
This is the Android standard to build apps. Here we disengage the UI to the state logic. 

---

To structure the system effectively, Swappio incorporates several architectural patterns.

The repository pattern is used to manage data access and persistence, providing a clean interface between the application and the database.

The facade pattern simplifies communication between the frontend and backend services, reducing complexity and improving usability.

The publisher-subscriber pattern is used to handle user activity events, allowing the system to react to interactions such as likes, messages, and purchases in a decoupled way.

These patterns improve modularity, reduce complexity, and enhance system flexibility.

## 3.6 Design Patterns

### Kotlin 
#### 1. Repository Pattern 
We centralize the access to data by creating a contract, so any repository has to implement it. 

#### 2. Singleton 
For the DB instance, not locale, we will use this so there is only one instance in charge of the acceso to data. 

#### 3. Observer Pattern 
We already use this because of the StateFlow and LiveData. The UI observes the changes in the ViewModel and the refresh does changes by itself. 


#### 4. Dependency Injection 
We already use this. Avoiding that the classes create the own dependencies, this makes easier the unitary tests. 

---

At the application level, Swappio uses design patterns that improve code organization and maintainability.

The MVVM pattern separates the user interface from business logic and data handling.

The observer pattern allows the interface to update dynamically based on user interactions and data changes.

The singleton pattern is used to manage shared resources such as user sessions.

These patterns contribute to a scalable and maintainable application.

## 3.7 Architectural Tactics

### Kotlin 

#### 1. Availability and Synchronization 
- Tactics: Daya Synchronization Strategy: The app always writes first in **Room**. Also, there is a service that detects when there is internet and synchronizes the changes.

#### 2. Performance
- Tactics: Image Caching: By using libraries like **Coil** so the images of the products don't download every time the user scrolls. 


# Implemented features

# Repositories 
- Kotlin: https://github.com/[Jmi205/SwappIO-Kotlin](https://github.com/Jmi205/SwappIO-Kotlin)
