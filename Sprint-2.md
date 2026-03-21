# 1. Business Questions
## Overview

For Sprint 2, Swappio focuses on business questions related to nearby discovery, contextual filtering, personalization, and user behavior analysis. These business questions were defined in Sprint 1 and remain aligned with the app’s value proposition, which combines trust, convenience, sustainability, and location based decision support.

## 1.2 Implemented / Planned Business Questions
| ID | Business Question | Type | Included in Sprint 1? | Justification / Rationale | Status | Owner | Evidence |
|----|-------------------|------|------------------------|---------------------------|--------|-------|----------|
| BQ1 | Which donation drop-off points are within ≤ X km of the user? | Type 2 | Yes | This question depends on current user location and nearby spatial data. It helps users quickly identify convenient donation options and improves the relevance of the app experience. | Planned | Kotlin subgroup | Donate flow design / Map Drop-off mockup |
| BQ2 | Which donation drop-off points are still open and within ≤ X km of the user? | Type 2 | Yes | This question combines user location with contextual information such as opening hours. It improves usability by reducing wasted effort and helping users complete donations more efficiently. | Planned | Kotlin subgroup | Charity details view / drop-off preview |
| BQ3 | Which nearby listings are most relevant to the buyer based on their search history? | Type 2 | Yes | This question supports contextual relevance and future recommendation logic for second-hand discovery. It improves marketplace usability and personalization. | Planned | Group | Home / marketplace flow |
| BQ4 | At which step of the Donate and Sell funnels does the highest drop-out occur? | Type 3 | Yes | This question requires telemetry and funnel analysis. It helps identify friction points in the main user flows and supports future design and product improvements. | Planned | Group | Proposed analytics pipeline |
| BQ5 | Which core app functionalities are used the most? | Type 3 | Yes | This question requires usage tracking and aggregation to identify the most valuable product features and guide prioritization decisions. | Planned | Group | Proposed analytics pipeline |

## 1.3 Feedback Adjustments
According to the Sprint 1 feedback, the Business Questions section was positively evaluated and the questions were considered correctly categorized and valuable. For that reason, the team kept the original business questions defined in Sprint 1.

The main feedback received in Sprint 1 was related to the consistency and completeness of the prospective user personas, not to the business questions themselves. Therefore, no major changes were required in the BQ set for Sprint 2.

For Sprint 2, the team prioritized the business questions that are more directly connected to the implemented and planned functionality of Swappio, especially the Type 2 questions related to nearby discovery, contextual filtering, and relevant item exploration.

## 1.4 Relationship Between Business Questions and the Solution


The business questions defined for Swappio are directly reflected in the overall product design and in the implementation decisions of both mobile subgroups.

Questions related to nearby discovery and contextual filtering influenced the design of donation-related flows, charity exploration, and future drop-off point functionality.

Questions focused on personalization influenced the Home and marketplace experience, where product browsing, category filtering, and future recommendation logic are aligned with the idea of showing more relevant content to users.

Questions about engagement and feature usage are connected to the proposed analytics pipeline, which is intended to track interactions across product browsing, charity discovery, donation actions, and future sell and messaging flows.

In the current state of the project, the Kotlin subgroup already supports part of these flows through implemented screens such as Home, Donate, Product Details, Charity Details, and Profile. The Flutter subgroup contributes to the same overall product goals through its own platform-specific implementation.

This ensures that Swappio’s features remain aligned with measurable objectives and with the project’s value proposition of trust, convenience, and sustainability.

# 2. Analytics Pipeline

## 2.1 Analytics Engine

The analytics engine in Swappio transforms raw user interaction data into meaningful insights that support decision-making.

The Flutter application captures user interactions through widget events, such as taps, navigation actions, likes, messages, and purchases. These interactions are sent to the analytics pipeline in real time.

The collected data is processed and aggregated to identify patterns in user behavior, engagement, and feature usage.

These insights are used to answer business questions and improve the application continuously.

Additionally, the system ensures that user data is collected and processed responsibly, respecting privacy and transparency principles.

## 2.2 Analytics Pipeline Diagram
#### HomeScreen
This screen implements the main marketplace experience, including trending products, category browsing, search functionality, and navigation to product details.

<img width="310" height="680" alt="image" src="https://github.com/user-attachments/assets/fd2d9bcc-39ee-402b-a111-2f2c99689ee5" />

#### ProductDetailScreen
This screen displays the detail of a selected product through route-based navigation with `productId`, supporting the marketplace browsing flow.

<img width="323" height="691" alt="image" src="https://github.com/user-attachments/assets/e67345ef-0414-46c6-8c8c-4f8aff728852" />

#### ProfileScreen
This screen presents the user profile and related account information.

<img width="309" height="677" alt="image" src="https://github.com/user-attachments/assets/940c25be-1695-4edc-befc-d6c4f247b1ab" />

#### DonateScreen
This screen supports the donation flow by displaying charities, categories, search, and charity exploration features.

<img width="326" height="699" alt="image" src="https://github.com/user-attachments/assets/c0657a66-4200-483c-8988-bca8cbd63929" />

#### CharityDetailScreen
This screen shows detailed information about a selected charity, including nonprofit verification, impact-related content, items needed, contact information, and a drop-off preview.

<img width="335" height="694" alt="image" src="https://github.com/user-attachments/assets/8d37e107-64c9-45c9-a0c7-7db3638e8bbd" />

# 3. Architectural design

### High-Level Architecture

<img width="1513" height="378" alt="image" src="https://github.com/user-attachments/assets/9b153a66-cdfb-4866-9b8c-1a6019b17968" />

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

Swappio is composed of several components that separate presentation, logic, and data responsibilities.

### 3.2.1 Shared Components of the Solution

#### Mobile Applications
The mobile applications provide the user interface for browsing products, exploring charities, viewing details, managing user information, and navigating across the main sections of the app.

#### Backend / API Layer
This layer is responsible for data retrieval, business rules, user-related operations, future authentication support, and analytics ingestion.

#### Operational Data Layer
This layer stores persistent data such as:

- users
- products
- charities
- drop-off points
- transactions
- messages
- favorites

#### Analytics Layer
The analytics layer captures user interaction events and processes them to answer business questions related to engagement, personalization, discovery, and feature usage.

#### External Services Layer
This layer includes third-party integrations such as:

- authentication services
- maps and geolocation services
- notifications
- analytics support services

### 3.2.2 Kotlin Subgroup Components

### Kotlin Component Diagram

<img width="1200" height="400" alt="MapaConceptual (16)" src="https://github.com/user-attachments/assets/2bec5125-bc65-421e-837e-298cd9508e37" />

The Kotlin implementation currently follows a simplified MVVM structure and already includes several core app components.

#### Domain Layer
The domain layer includes the core business entities of the application:

- Product
- Charity
- DropOffPoint
- User
- Transaction
- associated status enums

#### Repository Layer
The repository layer abstracts data access from the UI:

- ProductRepository / ProductRepositoryImpl
- UserRepository / UserRepositoryImpl
- CharityRepository / CharityRepositoryImpl
- DropOffRepository

At the current stage, repository implementations rely on local/mock data.

#### Presentation Layer
The presentation layer is composed of Jetpack Compose screens and ViewModels:

- HomeScreen / HomeViewModel
- DonateScreen / DonateViewModel
- ProfileScreen / ProfileViewModel
- ProductDetailScreen / ProductDetailViewModel
- CharityDetailScreen / CharityDetailViewModel

These components manage UI state and expose data to the interface through reactive state handling.

#### Navigation Layer
Navigation is centralized in `MainActivity` using `NavHost`, `composable`, and parameterized routes such as:

- `home`
- `donate`
- `sell`
- `inbox`
- `profile`
- `details/{productId}`
- `charity_details/{charityId}`

This supports scalable navigation and explicit transitions between screens.

### 3.2.3 Flutter Subgroup Components

Swappio is also composed of several components adapted to Flutter development.

The Flutter mobile application is built using widgets, which define the structure and behavior of the UI.

State management controls how data flows through the application and how the interface updates dynamically based on user interactions.

The API layer connects the Flutter app with backend services.

Backend services handle business logic, including user management, item listings, transactions, and messaging.

The database stores persistent data, while the analytics engine processes interaction data.

This separation ensures modularity, scalability, and efficient data flow.

## 3.3 Architectural Styles

Swappio uses a combination of architectural styles that support modularity, maintainability, and future scalability.

### 3.3.1 Shared Architectural Styles

#### 1. Client-Server Architecture
Swappio follows a client-server architecture because both mobile applications are designed to consume centralized data and services. The mobile apps are responsible for rendering the interface and capturing user interactions, while backend services are responsible for business logic, persistence, and analytics support.

#### 2. Layered Architecture
The project also follows a layered architecture, separating presentation responsibilities, business/domain logic, and data access responsibilities. This improves maintainability and allows each layer to evolve independently.

#### 3. Reactive / Event-Driven Behavior
Swappio incorporates reactive and event-driven behavior, where user interactions trigger interface updates, data changes, and future analytics processes.

### 3.3.2 Kotlin Architectural Styles

#### 1. Layered Architecture
The Kotlin implementation already reflects a layered organization of responsibilities. The project separates:

- presentation responsibilities through screens and ViewModels
- business/domain entities through domain models
- data access responsibilities through repositories
- navigation responsibilities through dedicated navigation configuration

This separation improves readability, modularity, and maintainability.

#### 2. Reactive UI Style
The Kotlin app follows reactive behavior through `StateFlow` and `collectAsState()`. This means that when the ViewModel state changes, the Compose UI updates automatically.

This approach is useful because Swappio includes screens with loading, success, and error states, along with search and filtering interactions that should be reflected immediately in the interface.

### 3.3.3 Flutter Architectural Styles

Swappio uses a combination of architectural styles adapted to Flutter development.

The system follows a client-server architecture, where the Flutter app communicates with backend services through APIs.

It also follows a layered architecture, separating presentation, business logic, and data layers.

Additionally, the system incorporates reactive and event-driven behavior, where user interactions trigger UI updates and analytics processes.

These styles ensure a scalable, maintainable, and responsive system.

## 3.4 Architectural Patterns

### 3.4.1 Kotlin Architectural Patterns

#### 1. MVVM (Model - View - ViewModel)
For the Kotlin mobile application, the architectural pattern used is MVVM. This pattern separates the user interface from presentation logic and state management.

- **Model:** domain entities such as Product, Charity, User, and DropOffPoint
- **View:** Compose screens such as HomeScreen, DonateScreen, and ProfileScreen
- **ViewModel:** classes such as HomeViewModel, DonateViewModel, and ProfileViewModel, which manage UI state and screen logic

This pattern improves maintainability, modularity, and testability.

#### 2. Repository Pattern
Repositories mediate access to data and isolate the ViewModels from direct data source handling. This improves modularity and prepares the app for future backend integration.

#### 3. Navigation Pattern
Navigation is implemented with `NavHost`, `composable`, and parameterized routes. This provides a structured and scalable way to manage transitions between screens and detailed views.

### 3.4.2 Flutter Architectural Patterns

Swappio incorporates architectural patterns that support a clean and modular design.

The repository pattern is used to manage data access and persistence between the app and backend.

The facade pattern simplifies communication between the Flutter frontend and backend services.

The publisher-subscriber pattern supports event handling, allowing the system to react to user interactions such as likes, messages, and purchases.

These patterns reduce complexity and improve system flexibility.


## 3.5 Design Patterns

### 3.5.1 Kotlin Design Patterns

#### 1. Repository Pattern
Data access is centralized through repository contracts and implementations, which makes the system more maintainable and prepares it for future backend integration.

#### 2. Observer Pattern
The Kotlin implementation already uses reactive observation through `StateFlow` and `collectAsState()`. The UI observes changes in the ViewModel and updates automatically when the state changes.

#### 3. State-Driven UI
The interface is rendered according to explicit UI states such as:

- Loading
- Success
- Error

This improves clarity and reliability in the screen behavior.

#### 4. Singleton Pattern
The Singleton pattern is appropriate for future centralized services such as authentication or backend access, although it is mainly considered for future integration rather than fully implemented across the current codebase.

### 3.5.2 Flutter Design Patterns

In Swappio, design patterns are adapted to Flutter’s reactive architecture.

We follow an MVVM-like structure, where the View is represented by Flutter widgets, the ViewModel handles business logic and state, and the Model represents the data.

Flutter naturally implements the observer pattern through its reactive UI system, where widgets rebuild automatically when the state changes.

State management plays a key role in ensuring efficient updates and consistent UI behavior.

Additionally, singleton patterns are used to manage shared resources such as user sessions and configuration data.

These patterns enable a scalable, reactive, and maintainable application.

## 3.6 Architectural Tactics

### 3.6.1 Kotlin

#### 1. Performance

- Search filtering instead of loading unnecessary data
- Category filtering for products and charities
- Parameterized navigation to retrieve only required detail data

#### 2. Reliability

- Explicit UI states: Loading, Success, Error
- Repository-based data access
- Separation between domain and UI concerns

#### 3. Usability

- Persistent bottom navigation
- Clear separation between Home, Donate, Sell, Inbox, and Profile
- Search and category filters in key screens

#### 4. Security

- Verified nonprofit badge in charity details
- Planned support for authentication in protected flows

### 3.6.2 Flutter

The Flutter application also applies tactics that support maintainability and responsiveness.

- Clear separation between widgets, state management, and service access
- Reactive UI updates based on user interaction
- Modular communication with backend services
- Scalable integration with analytics and external services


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
#### HomeScreen
This screen implements the main marketplace experience, including trending products, category browsing, search functionality, and navigation to product details.

<img width="310" height="680" alt="image" src="https://github.com/user-attachments/assets/fd2d9bcc-39ee-402b-a111-2f2c99689ee5" />

#### ProductDetailScreen
This screen displays the detail of a selected product through route-based navigation with `productId`, supporting the marketplace browsing flow.

<img width="323" height="691" alt="image" src="https://github.com/user-attachments/assets/e67345ef-0414-46c6-8c8c-4f8aff728852" />

#### ProfileScreen
This screen presents the user profile and related account information.

<img width="309" height="677" alt="image" src="https://github.com/user-attachments/assets/940c25be-1695-4edc-befc-d6c4f247b1ab" />

#### DonateScreen
This screen supports the donation flow by displaying charities, categories, search, and charity exploration features.

<img width="326" height="699" alt="image" src="https://github.com/user-attachments/assets/c0657a66-4200-483c-8988-bca8cbd63929" />

#### CharityDetailScreen
This screen shows detailed information about a selected charity, including nonprofit verification, impact-related content, items needed, contact information, and a drop-off preview.

<img width="335" height="694" alt="image" src="https://github.com/user-attachments/assets/8d37e107-64c9-45c9-a0c7-7db3638e8bbd" />



# Video 

Link: [OneDrive Video](https://uniandes-my.sharepoint.com/:v:/g/personal/jm_delgado2_uniandes_edu_co/IQDOVuYpdsBVT6k8FjioC-VRAVbMOiC9cpC6osswPM3u8pQ?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=tnQa1W)

# Repositories 
- Kotlin: [Jmi205/SwappIO-Kotlin](https://github.com/Jmi205/SwappIO-Kotlin)
- Dart + Flutter [k-alvarezr/SwappIO-Flutter](https://github.com/k-alvarezr/SwappIO-Flutter.git)