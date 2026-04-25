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
| BQ6 | Which core app functionalities are used the least? | Type 3 | It helps identify underused features that may require redesign, simplification, or removal. | Shared | | Planned | Analytics events / usage metrics |
| BQ7 | How long does it take to complete a donation and where do delays occur? | Type 3 | It helps detect friction points in the donation flow and improve the user experience. | Shared | | Planned | Funnel and timing metrics |
| BQ8 | In which areas and time slots do we see the highest concentration of donation attempts vs. confirmed donations? | Type 4 | It supports operational and strategic decisions related to donation behavior by area and time. | Shared | | Planned | Donation event aggregation |
| BQ9 | Which categories show the highest demand and the lowest supply in active listings in the last month? | Type 4 | It helps identify marketplace imbalance and can support future recommendation or inventory strategies. | Shared | | Planned | Listings and search data |
| BQ10 | Which screens have the highest spending time and the best conversion to an action? | Type 5 | It helps understand which screens generate engagement and which ones actually lead to relevant user actions. | Shared | | Planned | Screen events and conversion metrics |

# 3. Eventual Connectivity Strategies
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

The Kotlin subgroup implemented eventual connectivity using two complementary mechanisms: Firebase Firestore offline persistence and real-time connectivity detection.

First, Firestore persistent cache was enabled globally in `MainActivity`. This allows data retrieved from Firebase to remain available locally, so previously loaded content can still be displayed when the device loses internet connection.

Second, connectivity state is detected through a dedicated observer implemented in:

- `util/connectivity/ConnectivityObserver.kt`
- `util/connectivity/AndroidConnectivityObserver.kt`

This observer exposes the current network state, allowing the UI to react dynamically when connectivity changes.

The connectivity state is observed from `MainActivity`, where a global `ConnectivityBanner` is displayed whenever the user is offline. This banner informs the user that cached data will be shown when available.

Additionally, screens that require internet to complete critical actions receive the connectivity state explicitly. For example:

- `LoginScreen` blocks authentication when there is no internet connection
- `RegisterScreen` blocks registration when offline
- `AddProductScreen` is intended to block product publishing actions that require backend communication

This strategy allows the app to remain usable in offline read scenarios, while preventing invalid online-only actions when connectivity is unavailable.

# 4. Local Storage Strategy
## 4.2 Kotlin Local Storage Strategy
The Kotlin subgroup uses Firebase Firestore persistent offline cache as its main local storage strategy for previously retrieved remote data.

By enabling Firestore persistence globally, data fetched from Firebase can be stored locally on the device and accessed again when connectivity is lost. This allows the application to keep previously loaded content available without requiring a separate manual persistence layer for the current scope.

This strategy is especially useful for read-oriented screens such as Home, Donate, Product Details, Charity Details, and Profile, where previously retrieved information can still be displayed in offline mode.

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