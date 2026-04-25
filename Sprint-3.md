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
#### Authentication Offline Restriction Evidence
<img width="349" height="736" alt="image" src="https://github.com/user-attachments/assets/6efae923-9bc9-4a43-a063-60678a38ef90" />

<img width="354" height="741" alt="image" src="https://github.com/user-attachments/assets/6c816e6b-777b-4874-84ff-d12ebdd7bfdb" />


### Scenario 3: Connectivity is lost while using the app
If the user loses internet connection during app usage, the application detects the change and switches to offline mode. A connectivity banner is displayed to inform the user that cached data will be shown when available.
#### Offline Mode Evidence
<img width="357" height="792" alt="image" src="https://github.com/user-attachments/assets/440af0ca-83c6-4384-9944-c107d401ade7" />



### Scenario 4: Online-only actions attempted without connectivity
If the user tries to perform actions that require backend communication, such as login, registration, or adding a new product, the application blocks the action and informs the user that internet connection is required.
#### Add Product Offline Restriction Evidence
<img width="361" height="791" alt="image" src="https://github.com/user-attachments/assets/5b27b09a-f0b1-47d9-976b-1ff76bfa7d37" />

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
With Firestore offline persistence enabled, the Kotlin application can keep locally cached versions of previously retrieved data such as:

- products displayed in Home
- charities displayed in Donate
- product detail information
- charity detail information
- profile-related data previously loaded from Firebase

The exact availability of data in offline mode depends on whether that information was already requested successfully while the device had connectivity.

# 5. Caching Strategy
## 5.2 Kotlin Caching Strategy
The Kotlin subgroup uses Firebase Firestore persistent cache as its main caching strategy.

When the application retrieves data from Firebase while online, Firestore stores that information locally. If connectivity is later lost, the app can still access and display previously retrieved content from cache.

This strategy improves resilience and supports offline read scenarios without requiring repeated backend requests for already loaded information.

In practice, this caching strategy currently supports screens such as:

- Home
- Donate
- Product Details
- Charity Details
- Profile

As long as the user has already accessed those screens with internet connection before, cached data can still be shown when offline.

# 6. Multi-threading / Concurrency Strategy
## 6.2 Kotlin Concurrency Strategy
The Kotlin subgroup uses reactive asynchronous state handling to manage connectivity changes without blocking the UI.

Connectivity is observed through a flow-based mechanism in `AndroidConnectivityObserver`, and the current network state is collected in `MainActivity` using `collectAsState`. This allows the UI to react immediately when the device changes between online and offline states.

This strategy ensures that the application can:

- update the interface dynamically when connectivity changes
- display or hide the global connectivity banner
- enable or disable online-only actions such as login and registration
- keep the UI responsive while observing network state

This non-blocking reactive behavior is the main concurrency-related strategy currently implemented in the Kotlin platform.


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
- Firestore persistent offline cache enabled globally in `MainActivity`
- Connectivity detection through `ConnectivityObserver` and `AndroidConnectivityObserver`
- Global offline banner through `ConnectivityBanner`
- Offline mode support for previously loaded Firebase data
- Login blocked when there is no internet connection
- Register blocked when there is no internet connection
- Base integration of connectivity state into screens that require online actions
- Planned blocking of AddProduct when there is no internet connection

## 8. Ethics Video
https://youtu.be/GkXFk5xkcQM?si=JUqDgfJZEgPkxMdQ

## 9. App Evidence

# 10. Contributions per Team Member
During Sprint 3, Each subgroup had specific responsibilities according to its platform and implementation tasks. At the same time, both subgroups supported each other throughout the sprint by sharing progress, reviewing implementation decisions, discussing deliverable requirements, validating behaviors, and helping ensure consistency across the final delivery. Within each subgroup, the work was also collaborative, including implementation, testing, review, bug fixing, documentation, and preparation of the final deliverable.

| Member | Contributions |
|--------|---------------|
| Daniel Gómez | Contributed to the Sprint 3 wiki for the Kotlin platform, including the documentation of eventual connectivity scenarios, connectivity strategy, local storage strategy, caching strategy, concurrency strategy, and app evidence. Helped define the expected offline behavior of the app, reviewed implemented flows, organized screenshots and evidence for the deliverable, and collaborated in validation, review, and correction of small issues related to user experience, consistency, and connectivity behavior. Also participated in testing offline scenarios, reviewing the app’s behavior with and without connectivity, validating evidence for the deliverable, and checking that the implemented flows were consistent with the Sprint 3 requirements. |
| Juan Delgado | Implemented key Kotlin-side Sprint 3 improvements, including Firestore offline persistent cache, connectivity-related behavior, and architectural improvements through ViewModel factories. Applied fixes and adjustments derived from Sprint 2 feedback, improved stability in existing flows, supported the restriction of online-only actions when offline, and collaborated in testing, debugging, and validating the behavior of the app under different connectivity scenarios. Also participated in testing offline scenarios, reviewing the app’s behavior with and without connectivity, validating evidence for the deliverable, and checking that the implemented flows were consistent with the Sprint 3 requirements. |
| Pablo | Implemented the core connectivity detection mechanism for the Flutter platform. Developed the ConnectivityServiceViewModel using connectivity_plus to provide real-time network state observation. Integrated offline restrictions into critical flows, specifically blocking backend-dependent actions such as product creation (AddProductView) when the device is disconnected, ensuring appropriate user feedback via UI error messages. Collaborated in validating the expected eventual connectivity scenarios. |
| Catalina | Configured the persistent offline storage strategy for the Flutter app by enabling global Firestore caching in main.dart. Managed project dependencies (pubspec.yaml) and package updates required for Sprint 3 features. Conducted end-to-end validation of the offline read scenarios, ensuring that previously fetched data across the main screens remained accessible without internet. Assisted in the architectural structuring of the new business queries module. |
| Kevin | Led the frontend implementation of the Business Questions for the Flutter platform. Designed and developed the ReportsDashboardView, implementing interactive data visualizations using fl_chart to address BQ6 (least used functionalities), BQ9 (supply vs. demand), and BQ10 (screen conversion rates). Integrated the dashboard access point into the ProfileView and managed the navigation routing for the new analytics module. |

# Repositories 
- Kotlin: [Jmi205/SwappIO-Kotlin](https://github.com/Jmi205/SwappIO-Kotlin)
- Dart + Flutter [k-alvarezr/SwappIO-Flutter](https://github.com/k-alvarezr/SwappIO-Flutter.git)