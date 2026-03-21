# 1. Business Questions
## Overview

For Sprint 2, Swappio focuses on business questions related to nearby discovery, contextual filtering, personalization, and user behavior analysis. These business questions were defined in Sprint 1 and remain aligned with the app’s value proposition, which combines trust, convenience, sustainability, and location based decision support.

## 1.2 Implemented / Planned Business Questions
| ID | Business Question | Type | Included in Sprint 1? | Justification / Rationale | Status | Owner | Evidence |
|----|-------------------|------|------------------------|---------------------------|--------|-------|----------|

## 1.3 Feedback Adjustments

## 1.4 Relationship Between Business Questions and the Solution


The business questions defined for Swappio are directly reflected in the design and functionality of the Flutter application.

Questions related to user interaction, such as which items users engage with the most, led to the implementation of activity tracking, messaging, and interaction-based UI updates.

Questions about location and context influenced the integration of location-based discovery and drop-off features, allowing the app to adapt to the user’s environment.

Questions focused on personalization resulted in adaptive marketplace content, where the interface dynamically updates based on user behavior.

Questions about engagement guided the design of components such as the “Trending” section and interaction-driven UI elements.

In Flutter, these features are implemented through reactive UI updates, where widget states change based on user actions. This ensures that every feature in Swappio is aligned with a measurable objective and contributes to its value proposition of trust, convenience, and sustainability.

# 2. Analytics Pipeline

## 2.1 Analytics Engine

The analytics engine in Swappio transforms raw user interaction data into meaningful insights that support decision-making.

The Flutter application captures user interactions through widget events, such as taps, navigation actions, likes, messages, and purchases. These interactions are sent to the analytics pipeline in real time.

The collected data is processed and aggregated to identify patterns in user behavior, engagement, and feature usage.

These insights are used to answer business questions and improve the application continuously.

Additionally, the system ensures that user data is collected and processed responsibly, respecting privacy and transparency principles.

## 2.2 Analytics Pipeline Diagram

# 3. Architectural design

### High-Level Architecture

Swappio follows a client-server oriented mobile architecture in which the mobile applications act as the presentation layer, while backend and analytics services support data management, business logic, and future analytical processing.

The project is developed through two subgroups and two mobile technology stacks:

- **Kotlin subgroup:** Daniel Gómez and Juan Delgado
- **Flutter subgroup:** Pablo, Catalina, and Kevin

At the current stage, both subgroups contribute to the same product vision, but each platform has its own implementation details and internal architectural decisions.

The architecture is organized around the following main elements:

- **Mobile Applications:** Kotlin and Flutter clients that provide the user interface and user interaction flows.
- **Backend / API Layer:** responsible for business logic, persistent data access, and future integration with authentication and external services.
- **Operational Data Layer:** stores application entities such as users, products, charities, drop-off points, and transactions.
- **Analytics Layer:** processes user interaction events and supports business questions through telemetry and aggregated usage data.
- **External Services:** services such as authentication, maps/location, notifications, and other third-party integrations.

This architecture supports Swappio’s main goals: browsing products, exploring charities, supporting donate and sell flows, and preparing the application for future context-aware and analytics-driven features.

## 3.2 Architectural Components


Swappio is composed of several components adapted to Flutter development.

The Flutter mobile application is built using widgets, which define the structure and behavior of the UI.

State management controls how data flows through the application and how the interface updates dynamically based on user interactions.

The API layer connects the Flutter app with backend services.

Backend services handle business logic, including user management, item listings, transactions, and messaging.

The database stores persistent data, while the analytics engine processes interaction data.

This separation ensures modularity, scalability, and efficient data flow.

## 3.3 Architectural Styles


Swappio uses a combination of architectural styles adapted to Flutter development.

The system follows a client-server architecture, where the Flutter app communicates with backend services through APIs.

It also follows a layered architecture, separating presentation, business logic, and data layers.

Additionally, the system incorporates reactive and event-driven behavior, where user interactions trigger UI updates and analytics processes.

These styles ensure a scalable, maintainable, and responsive system.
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
###Flutter 
Swappio incorporates architectural patterns that support a clean and modular design.

The repository pattern is used to manage data access and persistence between the app and backend.

The facade pattern simplifies communication between the Flutter frontend and backend services.

The publisher-subscriber pattern supports event handling, allowing the system to react to user interactions such as likes, messages, and purchases.

These patterns reduce complexity and improve system flexibility.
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
###Flutter 

In Swappio, design patterns are adapted to Flutter’s reactive architecture.

We follow an MVVM-like structure, where the View is represented by Flutter widgets, the ViewModel handles business logic and state, and the Model represents the data.

Flutter naturally implements the observer pattern through its reactive UI system, where widgets rebuild automatically when the state changes.

State management plays a key role in ensuring efficient updates and consistent UI behavior.

Additionally, singleton patterns are used to manage shared resources such as user sessions and configuration data.

These patterns enable a scalable, reactive, and maintainable application.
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


# Implemented Features

## Kotlin

### Domain Models
- Charity  
- DropOffPoint  
- Product  
- Transaction  
- User  

### Repositories
- DropOffRepository  
- UserRepository  
- ProductRepository  

### ViewModels
- HomeViewModel  
- ProductDetailViewModel  
- ProfileViewModel  

### Screens
- HomeScreen  
- ProductDetailScreen  
- ProfileScreen  


# Repositories 
- Kotlin: [Jmi205/SwappIO-Kotlin](https://github.com/Jmi205/SwappIO-Kotlin)
- Dart + Flutter [k-alvarezr/SwappIO-Flutter](https://github.com/k-alvarezr/SwappIO-Flutter.git)