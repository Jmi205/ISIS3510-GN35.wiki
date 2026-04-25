## 1. Improvements after feedback
Based on the feedback received after Sprint 2, the Kotlin subgroup introduced several improvements to make the application more stable and consistent.

The purchase-related flow was adjusted by blocking screen rotation in order to avoid unintended state recreation and UI inconsistencies during navigation and interaction.

Form behavior was also improved to reduce issues related to state loss, incomplete input handling, and unstable transitions between screens. These adjustments were made to prevent the problems identified during the previous oral evaluation.

Additionally, the current Kotlin implementation was reviewed to keep the main flows more stable before continuing with the Sprint 3 features related to connectivity, local storage, caching, and concurrency.

# 2. Sprint 3 Business Questions

## 2.1 Overview
## 2.2 Implemented Business Questions
| ID | Business Question | Type | Why it is relevant | Platform | Owner | Status | Evidence |
|----|-------------------|------|--------------------|----------|-------|--------|----------|

# 3. Eventual Connectivity Strategies
## 3.2 Eventual Connectivity Scenarios
## 3.2 Eventual Connectivity Scenarios

### Scenario 1: Logged-in user opens the app without internet
If the user already opened the app before while connected, Firebase Firestore can provide previously cached data. In this case, the user can still access screens such as Home, Donate, Product Details, Charity Details, and Profile in offline mode, as long as the data was already retrieved before.

### Scenario 2: Non-authenticated user opens the app without internet
If the user opens the app without connectivity and no valid authenticated session is available, the app redirects the user to the authentication flow. Since login and registration require internet connection, these actions are blocked until connectivity is restored.

### Scenario 3: Connectivity is lost while using the app
If the user loses internet connection during app usage, the application detects the change and switches to offline mode. A connectivity banner is displayed to inform the user that cached data will be shown when available.

### Scenario 4: Online-only actions attempted without connectivity
If the user tries to perform actions that require backend communication, such as login, registration, or adding a new product, the application blocks the action and informs the user that internet connection is required.

### Scenario 5: Connectivity is restored
When connectivity returns, the application removes the offline warning state and allows the user to retry blocked actions and continue the full online flow.

## 3.3 Kotlin Connectivity Strategy

# 4. Local Storage Strategy
## 4.2 Kotlin Local Storage Strategy
## 4.3 Stored Data

# 5. Caching Strategy
## 5.2 Kotlin Caching Strategy

# 6. Multi-threading / Concurrency Strategy
## 6.2 Kotlin Concurrency Strategy

# 7. Implemented Features

### Previously implemented
- HomeScreen
- DonateScreen
- ProfileScreen
- ProductDetailScreen
- CharityDetailScreen
- HomeViewModel
- DonateViewModel
- ProfileViewModel
- ProductDetailViewModel
- CharityDetailViewModel
- ProductRepository / ProductRepositoryImpl
- UserRepository / UserRepositoryImpl
- CharityRepository / CharityRepositoryImpl
- DropOffRepository
- Navigation with `NavHost` and parameterized routes
- Search and category filtering in Home
- Search and category filtering in Donate
- Product detail navigation
- Charity detail navigation
- Local/mock repository-based data flow
- Simplified MVVM structure in Kotlin
- State-driven UI with loading, success, and error states

### Sprint 3 additions

## 8. Ethics Video

## 9. App Evidence

# 10. Contributions per Team Member

# Repositories 
- Kotlin: [Jmi205/SwappIO-Kotlin](https://github.com/Jmi205/SwappIO-Kotlin)
- Dart + Flutter [k-alvarezr/SwappIO-Flutter](https://github.com/k-alvarezr/SwappIO-Flutter.git)