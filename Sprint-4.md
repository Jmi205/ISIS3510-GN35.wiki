# Value Proposition

SwappIO is a marketplace for vintage and second-hand clothing. The value proposition
for the Flutter app is based on the features and business questions that are actually
implemented.
For buyers and sellers, the app turns informal resale into a guided flow:
authenticated identity, product detail with seller information, direct buyer-seller
chat, and a checkout with a simulated payment gateway.
Transaction integrity is central. Purchases and donations run as Firestore
transactions and batched writes that update the product status, the buyer and seller
balances, and the user's listings and purchases arrays as a single atomic operation.
A purchase either fully completes or fully fails, so the catalog can never show an
item as both available and already paid for.
The app stays usable under poor connectivity, which is the real context of a mobile
marketplace used on the street or in transit. Firestore offline persistence lets
users keep browsing the catalog and their activity, and writes are queued and synced
automatically when the connection returns.
The Impact Dashboard turns app usage into insight. Charts built with fl_chart show
feature usage, category demand versus supply, and screen performance.
Revenue model: SwappIO is transaction-based, taking a commission on each completed
sale processed through the payment gateway, with optional promoted listings. The
data already collected (transaction volume, styleTags demand, and activity per area)
is the data needed to set commissions and decide which categories or zones to
promote, which is what the dashboard measures.

# Design, implement and justify micro-optimization strategies within the app

## Kotlin Micro-optimization Strategy
This sprint we profiled the app, found concrete performance problems, and applied
targeted micro-optimizations. The optimizations below are documented in the
repository file PERFORMANCE_OPTIMIZATIONS.md.
Problems found while profiling:

Several screens created new Futures inside their build method, so a harmless
rebuild could repeat a Firebase or model read.
Product grids did not pass stable keys, which makes Flutter do more element
matching work when a product list refreshes.
Product thumbnails and detail images were decoded at their full source size even
though the UI only needed a bounded display size, which raised image memory use.

Optimizations applied:

ChatListView, CharityDetailView, DropoffMapView and SellerProfileView now cache
their loading Future in state and recreate it only on an explicit retry, so a
cosmetic rebuild no longer triggers a new network read.
Product grids in Home, Activity and Seller Profile now pass ValueKey(product.id)
to ProductCardView, so Flutter can reuse grid elements after a refresh instead of
rematching them.
Product card images use a bounded decode width of 700 pixels and product detail
images a bounded decode width of 1400 pixels, which lowers image decode memory.
ConnectivityServiceModel now exposes disposal for its connectivity stream
subscription, and the Home screen cancels its sync subscription in dispose, which
avoids leaked subscriptions.
Favorite taps on Home update the local favorite state optimistically instead of
triggering a full user reload, removing an unnecessary network round trip.
Safe const constructors were added where widgets have static inputs, reducing
rebuild cost.

How it was measured:
The profiling was done with Flutter DevTools. The Performance view was used to
compare Home and Product Detail frame times before and after scrolling the product
grids; the Memory view was used to compare image memory while opening Product Detail
and scrolling product cards; and the network and Firebase logs were used to confirm
that screens with cached Futures no longer repeat reads on cosmetic rebuilds. The
before and after captures from DevTools are attached in this section.

### Optimized Feature
Features
The features below are grouped by sprint.
Sprint 2

User Authentication: registration and login through Firebase Authentication
(FirebaseAuthServiceViewModel).
Home Feed and Catalog: browse available second-hand items, with tag filtering and
in-memory search (HomeView).
Product Details: item condition, images, description and seller information
(ProductDetailView, SellerProfileView).
User Profile: user information and profile picture (ProfileView).
Direct Chat System: real-time buyer-seller messaging (ChatListView,
ChatDetailView, ChatViewModel).
Add Product Form: listing form with image selection, input validation and currency
formatting (AddProductView, SellView).

Sprint 3

Checkout and Payment Simulation: checkout flow with a mocked payment gateway
(MockPaymentGatewayViewModel).
Atomic Purchase Processing: purchaseProduct runs a Firestore runTransaction that
debits the buyer, credits the seller, marks the product as sold, and updates both
users' purchases and listings arrays in one atomic operation.
Atomic Donation Processing: donateProduct runs a Firestore runTransaction that
marks the product as donated, links it to the charity, and updates the owner's
listings.
Offline-tolerant Listing Creation: createProduct uses a Firestore WriteBatch. With
offline persistence enabled, a listing created without connection is queued locally
and committed when the connection returns.

Sprint 4

Impact / Reports Dashboard: ReportsDashboardView shows bar, pie and table
visualizations with fl_chart and reacts to connectivity changes, showing an offline
banner.
Connectivity-aware UI: ConnectivityServiceViewModel exposes a broadcast
Stream<bool> of online/offline status that views subscribe to.
Offline-first caching and sync: cached product, category and user data with per-type expiry, plus a pending-actions queue that replays offline writes when the connection returns (LocalStorageServiceModel, see the Local Storage and Eventual Connectivity sections).

This Flutter app and the native Android app are two implementations of the same
product. The feature list and business questions are shared; the implementation
strategies differ because Flutter and Android-native provide different tools.
Business Questions
To be completed: list the business questions implemented in the Flutter app, each labelled with its sprint (2, 3 or 4).

### Profiling Before Optimization

The `HomeScreen` flow was profiled using Android Studio Profiler before applying the optimization.

Device used:
- motorola moto g(20)
- Android 11
- API 30

Profiler tool:
- Android Studio Profiler
- Find CPU Hotspots
- Callstack Sample

Tested flow:
- Open `HomeScreen`.
- Scroll through the product catalog.
- Use the search bar.
- Open a product detail.
- Return to `HomeScreen`.

Initial profiling duration:
- 39.7 seconds

#### Before Optimization - CPU Summary

<img width="900" height="300" alt="home_profiler_before_summary" src="https://github.com/user-attachments/assets/b667be19-5cb0-4f95-8ad2-3d09285024ca" />


#### Before Optimization - Top Down Analysis

<img width="950" height="400" alt="home_profiler_before_top_down" src="https://github.com/user-attachments/assets/56bfcd03-4fa7-4b1d-a5a8-425cbbed57a4" />


### Observed Issue

Before the optimization, `HomeScreen` called `loadHomeData()` every time the screen resumed. This meant that when the user opened a product detail and returned to Home, the app could reload user data, tags, and products again.

This behavior could generate unnecessary backend calls, UI loading work, and recompositions. It also made the Home catalog flow a good candidate for micro-optimization.

### Implemented Optimization

The Kotlin subgroup implemented several micro-optimizations in the Home catalog flow.

1. **Avoid unnecessary Home reloads**

`HomeScreen` now calls `refreshHomeDataIfNeeded()` instead of always calling `loadHomeData()` on every `ON_RESUME`. This prevents repeated data loading when the user returns from `ProductDetailScreen` shortly after the data was already loaded.

2. **Parallel data loading**

Home data requests for the user profile, product tags, and trending products are executed in parallel using `async` with `Dispatchers.IO`. This reduces sequential waiting time when loading independent data sources.

3. **Stable product list rendering**

`LazyVerticalGrid` now uses stable keys with `key = { product.id }`. This allows Compose to better identify product items during recomposition, filtering, and scrolling.

4. **Reduced ProductCard object recreation**

`ProductCard` now remembers the image URL and placeholder painter, reducing repeated object creation during recomposition.

### Code Evidence

Before optimization:

```kotlin
if (event == Lifecycle.Event.ON_RESUME) {
    viewModel.loadHomeData()
}
```

After optimization:

<img width="543" height="105" alt="image" src="https://github.com/user-attachments/assets/aba34385-5a14-4e31-b0e4-145612af8e3f" />


Before optimization:

```kotlin
items(state.filteredProducts) { product ->
    ProductCard(
        product = product,
        isFavorite = state.favoriteIds.contains(product.id),
        onFavoriteClick = { onToggleFavorite(product.id) },
        onClick = { onProductClick(product.id) }
    )
}
```

After optimization:

<img width="686" height="338" alt="image" src="https://github.com/user-attachments/assets/29a6b436-0742-4124-89b0-b1597322ab00" />


ProductCard optimization:

<img width="727" height="200" alt="image" src="https://github.com/user-attachments/assets/63ef3519-3288-4a22-9a93-81a45fa13864" />

### Profiling After Optimization

The same `HomeScreen` flow was profiled again after applying the optimization.

Final profiling duration:
- 33.24 seconds

#### After Optimization - CPU Summary

<img width="900" height="400" alt="home_profiler_after_summary" src="https://github.com/user-attachments/assets/d5fa4074-ae36-4d72-9797-9feececa8fba" />


#### After Optimization - Top Down Analysis

<img width="950" height="400" alt="home_profiler_after_top_down" src="https://github.com/user-attachments/assets/db165ec7-bf1a-4643-99f3-1a22c58ee7f0" />


### Result

After the optimization, the profiled `HomeScreen` flow duration was reduced from 39.7 seconds to 33.24 seconds under the same test scenario. This represents an approximate reduction of 16.3% in the measured flow duration.

The optimization also improves the user experience by preventing unnecessary reloads when returning to Home, reducing repeated UI work, and making product list rendering more stable during scrolling, searching, and navigation.

# Functionalities and Design details
## Features
### Juan Delgado

#### Sprint 2
* **User Authentication:** Secure login and registration flows.
* **Home Feed & Catalog:** Browse available vintage and second-hand clothing items.
* **Product Details:** View specific item details, condition, images, and seller information.
* **Basic User Profile:** View user information and profile picture.
* **Direct Chat System:** Real-time messaging between buyers and sellers to negotiate or ask for details.
* **Add Product Form:** Secure form to list items with image pickers, character limit validations, and currency formatting.

#### Sprint 3

* **Checkout & Payment Simulation:** A checkout screen with UI masks for credit cards and payment simulation.
* **Atomic Purchase Processing:** Backend integration using Firestore Batch transactions to simultaneously record the purchase, update the product status to "SOLD", and link the purchase to the buyer's profile securely.
* **Online-only Product Publishing Restriction:** Product publishing actions that require backend communication and image upload are restricted when there is no internet connection, preventing incomplete uploads and inconsistent backend state.


#### Sprint 4 (Current)
* **User Impact Dashboard (Stats):** A concurrent dashboard calculating total earnings, spending, and active listings.
* **App Settings Management:** A settings screen to toggle Dark Mode and Notifications using modern local storage.

### Daniel Gómez

#### Sprint 2
* **Donate Screen:** Implemented the donation browsing experience, including charity exploration and category-based navigation.
* **Charity Detail Screen:** Implemented the detailed charity view with nonprofit information, impact content, contact information, and drop-off preview.
* **Domain and Repository Support:** Contributed to the Kotlin domain models and repository-based structure used by the donation and marketplace flows.

#### Sprint 3
* **Connectivity Observer:** Implemented the Kotlin network state observer used to detect online and offline states.
* **Global Connectivity Banner:** Added a global offline banner that informs users when the app is working with limited connectivity.
* **Offline Authentication Restriction:** Integrated connectivity state into authentication screens to block login and registration when there is no internet connection.
* **Connectivity State Integration:** Supported the restriction of online-only actions when connectivity is unavailable.
* **Sprint 3 Connectivity Documentation:** Documented the Kotlin eventual connectivity, local storage, caching, and concurrency strategies.

#### Sprint 4 (Current)
* **Recently Viewed Products Cache:** Implemented a new caching feature that stores products opened by the user in local persistent storage.
* **RecentlyViewedScreen:** Added a new screen where users can access products they previously opened.
* **Offline Recent Products Access:** Recently viewed products remain available without internet connection because the screen reads from a local DataStore cache.
* **Product Detail Tracking:** Integrated the cache with `ProductDetailViewModel`, so each product opened by the user is saved as recently viewed.


## Business Questions

The following table summarizes the Business Questions defined across Sprint 2, Sprint 3, and Sprint 4. Sprint 4 introduces five new Business Questions, different from the previous ones, and aligned with the new features implemented during this sprint.

### Sprint 2 Business Questions

| ID | Business Question | Type | Owner / Platform | Status |
| :--- | :--- | :--- | :--- | :--- |
| BQ1 | Which donation drop-off points are within ≤ X km of the user? | Type 2 | Kotlin subgroup | Planned / Defined |
| BQ2 | Which donation drop-off points are still open and within ≤ X km of the user? | Type 2 | Kotlin subgroup | Planned / Defined |
| BQ3 | Which nearby listings are most relevant to the buyer based on their search history? | Type 2 | Group | Planned / Defined |
| BQ4 | At which step of the Donate and Sell funnels does the highest drop-out occur? | Type 3 | Group | Planned / Defined |
| BQ5 | Which core app functionalities are used the most? | Type 3 | Group | Planned / Defined |

### Sprint 3 Business Questions

| ID | Business Question | Type | Owner / Platform | Status |
| :--- | :--- | :--- | :--- | :--- |
| BQ6 | Which core app functionalities are used the least? | Type 3 | Shared | Planned |
| BQ7 | How long does it take to complete a donation and where do delays occur? | Type 3 | Shared | Planned |
| BQ8 | In which areas and time slots do we see the highest concentration of donation attempts vs. confirmed donations? | Type 4 | Shared | Planned |
| BQ9 | Which categories show the highest demand and the lowest supply in active listings in the last month? | Type 4 | Shared | Planned |
| BQ10 | Which screens have the highest spending time and the best conversion to an action? | Type 5 | Shared | Planned |

### Sprint 4 Business Questions

| ID | Business Question | Type Question | Owner | Related Feature | Platform |
| :--- | :--- | :--- | :--- | :--- | :--- |
| BQ11 | Which products has a specific user recently viewed and cached locally for offline access? | Type 2 | Daniel Gómez | Recently Viewed Products Cache | Kotlin |
| BQ12 | What is the total amount of money earned and spent by a user in their transaction history? | Type 2 | Juan Delgado | User Impact Dashboard | Kotlin |
| BQ13 | What percentage of active users enable Dark Mode in the app settings? | Type 3 | Catalina Alvarez | App Settings Management | Flutter |
| BQ14 | Which app screens generate the highest engagement and conversion to relevant actions? | Type 5 | Kevin Alvarez | Reports Dashboard | Flutter |
| BQ15 | Which product searches or categories show repeated user interest during browsing sessions? | Type 4 | Pablo Urbina | Search, Catalog or Reports Feature | Flutter |

## Eventual Connectivity Strategy

1. **Firestore Persistent Cache:** The Kotlin app globally enables Firestore persistent cache. This allows previously fetched remote data, such as the home feed, product details, profile data, charities, and activity-related information, to remain available when the device loses internet connection.

2. **Connectivity Detection and UI Feedback:** The app observes connectivity changes through `ConnectivityObserver` and `AndroidConnectivityObserver`. When the device is offline, a global `ConnectivityBanner` is displayed to inform the user that cached data may be shown.

3. **Online-only Action Restrictions:** Actions that require an active backend connection, such as login, registration, checkout, and product publishing with image upload, are restricted or handled carefully when the device is offline. This avoids incomplete operations, failed uploads, and inconsistent backend state.

4. **Settings Offline Access:** App settings such as Dark Mode and Notifications work offline because they are stored locally using Jetpack DataStore.

5. **Recently Viewed Products Offline Access:** The Recently Viewed Products feature supports offline usage because it reads from a local DataStore cache. Once a user opens a product detail screen, lightweight product metadata is saved locally. If the device later loses connectivity, the `RecentlyViewedScreen` can still display the cached products without requesting Firebase.

6. **Sprint 4 Feature Strategies:** 
   - The User Impact Dashboard relies on Firestore data and can benefit from Firestore persistent cache when previously loaded data is available.
   - App Settings work offline because preferences are stored locally using DataStore.
   - Recently Viewed Products work offline because they are stored in a local cache.

## Local storage Strategy(ies).

The Kotlin app uses Jetpack DataStore as its main local storage mechanism for Sprint 4 features.

* **Settings Storage:** DataStore is used to save user configurations such as the Dark Mode toggle and Push Notifications status. These preferences are persisted locally and exposed as reactive `Flow` values, allowing the UI to update automatically when the user changes a setting.

* **Recently Viewed Products Storage:** DataStore is also used to persist a lightweight local cache of products opened by the user. The cached product metadata includes product id, name, price, image URL, brand, size, location, condition, style tags, owner id, view count, and last viewed timestamp.

* **Justification:** DataStore works asynchronously and integrates naturally with Kotlin Coroutines and Flow. This prevents local disk operations from blocking the main UI thread and supports a reactive Compose UI. It also allows selected data to remain available when the device has no internet connection.

## Multi-threading Strategy(ies).
* **Network Concurrency (I/O):** Instead of fetching data sequentially, we use `async` with `Dispatchers.IO` to launch parallel threads. This allows us to fetch both the "User Products" collection and the "User Purchases" collection from Firebase at the exact same time, drastically reducing loading times.
* **CPU Concurrency (Computational):** Once the data is retrieved, we use `withContext(Dispatchers.Default)` to switch to a CPU-optimized thread pool. Here, the app iterates through potentially hundreds of records to filter active listings and calculate mathematical totals (earnings/spent), completely offloading this heavy lifting from the UI thread.

* **Reactive Cache Loading:** The Recently Viewed Products feature exposes cached products through a Flow-based repository and collects them from the ViewModel using Compose state. This allows the UI to react to local cache changes without blocking the main thread.

The Flutter app combines Firestore offline persistence with its own pending-actions
queue, so the app stays usable offline and finishes the user's work once the
connection returns.
Firestore offline persistence is the first layer. In CacheConfigurationModel,
Firestore is configured with persistenceEnabled set to true and cacheSizeBytes set
to Settings.CACHE_SIZE_UNLIMITED, so any document already fetched stays readable with
no connection.
On top of that, the app has its own queue for writes that should survive being
offline. When a write such as creating a product, toggling a favorite or sending a
chat message happens without connection, the Firestore service does not just fail.
It saves the change to the local cache so the UI updates immediately, and it adds a
pending action to LocalStorageServiceModel describing the operation, its payload, a
dedupe key and an attempts counter.
The sync engine lives in the Firestore service. It listens to the connectivity
stream, and when the device comes back online it calls syncPendingActions(). That
method walks the stored pending actions, replays each one against Firestore
(createProduct, setFavorite or sendMessage), and removes it on success. If one fails,
its attempts counter and last error are updated and it stays in the queue for the
next attempt, so a single failing action does not block the others.
The current sync status is exposed through EventualConnectivityStateModel, which
carries whether the app is online, whether it is syncing, how many actions are
pending and the last error. The Firestore service publishes this state on a
broadcast stream, and the home screen subscribes to it to show the user a banner
when there is cached or pending data.
One limitation: atomic transactions used by purchaseProduct and donateProduct still
need a live connection, because Firestore does not queue transactions offline. A
purchase attempted offline fails with a clear error instead of appearing to succeed,
which is the right behaviour for a payment.


## Caching Strategy(ies)

The Kotlin app uses multiple caching layers to improve resilience, reduce repeated backend requests, and support offline access.

1. **Firestore Persistent Cache:** Firestore persistent cache is enabled globally. This allows previously retrieved remote data, such as products, user profiles, charities, product details, and activity data, to remain available locally when connectivity is lost.

2. **Recently Viewed Products Cache:** Sprint 4 adds a local caching feature for recently viewed products. When a user opens a product detail screen, lightweight metadata from that product is saved locally using Jetpack DataStore. This metadata includes product id, name, price, image URL, brand, size, location, condition, style tags, owner id, view count, and last viewed timestamp.

3. **RecentlyViewedScreen:** The cached products are displayed in a new RecentlyViewedScreen. Since the screen reads from local DataStore instead of Firebase, it can load quickly and remain available without internet connection.

4. **Cache Size Management:** The local recently viewed cache keeps the most recent products and limits the stored list to avoid unnecessary growth.

5. **Business Value:** This caching strategy improves product rediscovery. Users can return to items they were considering without searching again, and the app can use this information to understand which products or styles generate repeated interest.

# App Evidence

## Kotlin Sprint 4 Evidence

### Recently Viewed Products Cache

The Recently Viewed Products Cache feature was implemented as a Sprint 4 caching feature for the Kotlin app. When the user opens a product detail screen, lightweight product metadata is stored locally using Jetpack DataStore. This allows the app to display recently viewed products without requesting Firebase again.

This feature supports:
- local caching through DataStore
- offline access to previously viewed products
- product rediscovery
- a new Sprint 4 view: `RecentlyViewedScreen`

#### Profile Access Evidence

The Profile screen now includes a new activity option called **Recently Viewed**. This option allows the user to navigate to the new RecentlyViewedScreen.

<img width="342" height="728" alt="recent1" src="https://github.com/user-attachments/assets/7079a0d4-6e90-471d-9fdc-3cbfad3f35cd" />


#### Cached Products Evidence

After opening a product detail screen, the product is saved locally and appears in the RecentlyViewedScreen. The screen displays cached product metadata such as image, name, price, brand, size, and location.

<img width="325" height="727" alt="recent2" src="https://github.com/user-attachments/assets/68a5215b-5372-42ec-beee-19251a7a502b" />

#### Empty State / Clear Cache Evidence

The RecentlyViewedScreen also includes an empty state for cases where no products have been cached yet or when the user clears the recently viewed cache.

<img width="328" height="728" alt="recent3" src="https://github.com/user-attachments/assets/3dc9ccd2-3cad-4b09-b442-dd509f2d2459" />

#### Offline Behavior Evidence

After the products were cached locally, the device was placed in airplane mode. The RecentlyViewedScreen continued displaying the cached products because the feature reads from local DataStore instead of requesting Firebase.

<img width="375" height="800" alt="image" src="https://github.com/user-attachments/assets/dfcacade-ce28-4665-9627-d8cb532a6644" />


# Sprint 4 - Flutter App

## Value Proposition

SwappIO is a marketplace for vintage and second-hand clothing. The value proposition
for the Flutter app is based on the features and business questions that are actually
implemented.

For buyers and sellers, the app turns informal resale into a guided flow:
authenticated identity, product detail with seller information, direct buyer-seller
chat, and a checkout with a simulated payment gateway.

Transaction integrity is central. Purchases and donations run as Firestore
transactions and batched writes that update the product status, the buyer and seller
balances, and the user's listings and purchases arrays as a single atomic operation.
A purchase either fully completes or fully fails, so the catalog can never show an
item as both available and already paid for.

The app stays usable under poor connectivity, which is the real context of a mobile
marketplace used on the street or in transit. Firestore offline persistence lets
users keep browsing the catalog and their activity, and writes are queued and synced
automatically when the connection returns.

The Impact Dashboard turns app usage into insight. Charts built with fl_chart show
feature usage, category demand versus supply, and screen performance.

Revenue model: SwappIO is transaction-based, taking a commission on each completed
sale processed through the payment gateway, with optional promoted listings. The
data already collected (transaction volume, styleTags demand, and activity per area)
is the data needed to set commissions and decide which categories or zones to
promote, which is what the dashboard measures.

---

## Micro-optimization Strategies

This sprint we profiled the Flutter app using **Flutter DevTools**, found concrete performance bottlenecks, and applied targeted micro-optimizations. 

### Problems found while profiling:
1. **High Image Memory Usage:** Product thumbnails and detail images were decoded at their original, full-source resolution (e.g., 4K camera photos) even though the UI only displayed them in small bounded boxes, causing massive memory footprint spikes.
2. **Unstable Grid Rendering:** Product grids did not pass stable keys. When the list refreshed, Flutter had to perform heavy element matching, causing frame drops (jank) during scroll.
3. **Sequential Data Loading:** The Home screen waited for independent data sources sequentially, increasing the total time a user stared at a loading screen.
4. **Repeated Backend Reads:** Several screens created new `Futures` directly inside their `build` method. A cosmetic UI rebuild triggered completely new Firebase reads.

### Implemented Optimizations:
* **Bounded Image Decoding:** Product card images now use a bounded decode width of 700 pixels, and product detail images use 1400 pixels (`cacheWidth`).
* **Element Reuse:** Product grids in Home, Activity, and Seller Profile now pass `ValueKey(product.id)` to `ProductCardView`, allowing Flutter to reuse grid elements efficiently.
* **Parallel Loading:** `ProductViewModel.loadHomeData()` now uses `Future.wait` to load all data concurrently.
* **Future Caching:** `SellerProfileView` and `CharityDetailView` now cache their loading `Future` in the State class (`initState`), preventing redundant network requests on rebuilds.

### Profiling Before & After Optimization

*(The flow profiled was: Open HomeView, scroll through the product catalog, open ProductDetailView, and return).*

#### 1. Memory Profiling (Image Decoding Issue)
Before the optimization, decoding full-resolution images caused the memory to spike dangerously high. By applying `cacheWidth`, the memory footprint was drastically reduced and stabilized.

<img width="1600" height="164" alt="image" src="https://github.com/user-attachments/assets/5c8de8db-5a3f-40db-a494-a1d3cd963a22" />
<img width="1600" height="732" alt="image" src="https://github.com/user-attachments/assets/ea1dd528-e956-471b-acf4-7a8b38bd0aa7" />
<img width="1600" height="174" alt="image" src="https://github.com/user-attachments/assets/2cead9bc-6fdf-469e-8c26-0cb892bb18a8" />


#### 2. Performance Profiling (Frame Build Times)
Before caching the futures and using `ValueKey`, scrolling triggered UI jank (red frames exceeding the 16ms budget). After optimization, the frame build times are stable and strictly green.

<img width="1600" height="133" alt="image" src="https://github.com/user-attachments/assets/fe3669ac-f042-4392-9158-d2275c3a6c9c" />
<img width="1600" height="719" alt="image" src="https://github.com/user-attachments/assets/1c66ac06-ae14-4818-b3e2-39f243d9d619" />
<img width="1600" height="631" alt="image" src="https://github.com/user-attachments/assets/8f8caa92-c7b5-4fc8-9b3c-4a302bcfde7f" />


### Code Evidence (Implementation Snippets)

**1. Bounded Image Decoding (Reducing Memory Pressure)**
<img width="522" height="219" alt="image" src="https://github.com/user-attachments/assets/04c7cf2c-84e1-4ae7-a16b-19f5ee68364b" />

**2. Parallel Data Loading (Home Start-up Time)**
<img width="705" height="240" alt="image" src="https://github.com/user-attachments/assets/c75de471-a684-49cd-8ce4-552bd0b1dd14" />

**3. Stable Grid Rendering (Improving FPS during scroll)**
<img width="513" height="92" alt="image" src="https://github.com/user-attachments/assets/a9cb3967-facd-443c-bbd5-2e49cf913397" />

**4. Caching Futures inside State (Avoid repeating reads on rebuild)**
<img width="875" height="391" alt="image" src="https://github.com/user-attachments/assets/9fd8e3d6-7897-4f81-b1e9-cf16da8c5db7" />

---

## Functionalities and Design Details

### Features

The features below are grouped by team member and organized by sprint to clearly demonstrate individual contributions across the development lifecycle.

#### Kevin Alvarez

##### Sprint 2
* **User Authentication:** Implemented secure registration and login flows through Firebase Authentication (`FirebaseAuthServiceViewModel`).
* **User Profile:** Developed the primary profile view showcasing user information and profile picture customization (`ProfileView`).

##### Sprint 3
* **Checkout & Payment Simulation:** Designed the main checkout interface with custom visual input masks for credit cards and fully functional payment simulation (`MockPaymentGatewayViewModel`).

##### Sprint 4 (Current)
* **Impact / Reports Dashboard:** Created the analytics dashboard showcasing transaction history, earnings, and circular economy metrics using `fl_chart` visualizations, completely integrated with an offline-aware cache system (`ReportsDashboardView`).


#### Pablo Urbina

##### Sprint 2
* **Home Feed and Catalog:** Developed the main clothing marketplace catalog featuring custom tag-based filtering and optimized in-memory search operations (`HomeView`).
* **Product Details:** Implemented item details layouts displaying item condition, descriptions, imagery, and dedicated seller profiles (`ProductDetailView`, `SellerProfileView`).

##### Sprint 3
* **Atomic Purchase Processing:** Formulated transactional purchase logic via Firestore `runTransaction` to handle debiting, crediting, updating item status to "SOLD", and appending records atomically.
* **Atomic Donation Processing:** Engineered the donation processing flow via Firestore `runTransaction` to atomically mark clothing items as donated, link them to the charity, and update user listings.

##### Sprint 4 (Current)
* **Connectivity-aware UI:** Built the centralized network status observer exposing a broadcast `Stream<bool>` of real-time online/offline connectivity states to adapt active views dynamically (`ConnectivityServiceViewModel`).


#### Catalina Alvarez

##### Sprint 2
* **Direct Chat System:** Built real-time peer-to-peer messaging layouts and channels to connect buyers and sellers directly within the marketplace (`ChatListView`, `ChatDetailView`, `ChatViewModel`).
* **Add Product Form:** Formulated secure product creation forms with native device image selection, input character validations, and automatic currency formatting (`AddProductView`, `SellView`).

##### Sprint 3
* **Offline-tolerant Listing Creation:** Structured product publishing logic using a Firestore `WriteBatch` that securely queues pending offline drafts locally and commits them automatically when connection returns.

##### Sprint 4 (Current)
* **App Settings Management:** Integrated modern preference preference managers allowing users to toggle local application configurations like Dark Mode and Push Notifications instantly via device storage (`AppThemeView`).

## App Evidence

### 1. Administrative & Business Analytics Dashboard (Kevin Alvarez)
As specified in our Analytics Stack design, global business intelligence metrics and high-level Business Questions (BQs) are strictly decoupled from the client application to protect sensitive data and optimize mobile performance. 

The web-based Administrative Dashboard is built using `Streamlit` and integrates securely with Firebase via the `firebase-admin` SDK. It processes raw database collections using `Pandas` to deliver real-time operational insights:

#### Real-time Analytics Stack & Category Demand (BQ6 & BQ15)
The administrative presentation layer renders dynamic Plotly visualizations mapping global style tag preferences and active product category distribution to understand marketplace trends.

<img width="743" height="433" alt="image" src="https://github.com/user-attachments/assets/d1dc1eb7-d8d3-4125-a528-b683b516eeeb" />

#### User Engagement Pipeline & Financial Ingestion (BQ9 & BQ10)
The pipeline monitors administrative metrics, mapping user interaction types (screen views, favorites, and real-time chat concurrency) alongside securely processed online transaction volumes.

<img width="1449" height="368" alt="image" src="https://github.com/user-attachments/assets/6aa28e58-f483-4a96-be55-589e2f82bcac" />

---

### 2. Centralized Connectivity Observer & UI State (Pablo Urbina)
To ensure high resilience under unstable network scenarios, the Flutter client application uses a continuous stream provider to detect changes in network status. 

#### Context-Aware Feedback
When connection is lost, the reactive UI architecture captures the state changes emitted by the centralized network provider, notifying the user through real-time feedback channels that they are browsing cached disk documents securely.

**[ARRASTRA AQUÍ TU CAPTURA DE PANTALLA MÓVIL: Muestra el banner de conectividad o estado offline en el teléfono]**

---
## Analytics Stack and Pipeline Architecture

To maintain a strict separation of concerns and protect business intelligence data, SwappIO implements a decoupled Analytics Pipeline. Global business metrics and Business Questions (BQs) are not exposed to the end-user client application. Instead, data generated by mobile clients is ingested into Firebase, processed externally, and visualized in a dedicated Administrative Dashboard.

### Pipeline Lifecycle Stages

1. **Data Generation & Ingestion (Mobile App + Firebase):**
   The mobile application acts as the data producer. Operational actions (such as completing an atomic transaction, toggling Dark Mode, or performing a search query) are automatically recorded in Firebase Firestore and Firebase Auth. 

2. **Data Extraction & Transformation (ETL Layer):**
   A specialized external service (Python script utilizing the `firebase-admin` SDK) acts as the ETL (Extract, Transform, Load) orchestrator. This script securely pulls raw collections from Firestore, transfers them into memory, and uses libraries like `Pandas` and `NumPy` to clean, aggregate, and perform the mathematical calculations required to solve Type 3 and Type 4 Business Questions.

3. **Data Visualization (Admin Dashboard):**
   The aggregated results are rendered in an isolated, web-based Administrative Dashboard built with `Streamlit` (or a separate Python dashboarding framework). This dashboard is strictly confidential and restricted to platform administrators to monitor circular economy metrics, screen performance, and global user behavior.

### Pipeline Architecture Diagram Description

* **[Client Layer]** Flutter Mobile App (Logs events, clicks, and transactions) 
       │
       ▼ (Asynchronous Writes)
* **[Storage Layer]** Firebase Cloud Firestore & Auth (Raw unstructured data store)
       │
       ▼ (Secure Service Account Ingestion via API)
* **[Analytics ETL Layer]** Python Aggregator (Pandas / NumPy data processing)
       │
       ▼ (Reactive State / Hot Reload)
* **[Presentation Layer]** Isolated Admin Web App (Visualizes charts for BQs 1-11)
---

## Eventual Connectivity Strategy

The Flutter app uses Firestore offline persistence as its main eventual connectivity
mechanism, together with connectivity feedback in the UI.

In main.dart, before the app starts, Firestore is configured with
persistenceEnabled set to true and cacheSizeBytes set to
Settings.CACHE_SIZE_UNLIMITED. Every document already fetched (catalog, profile,
activity, chats) stays readable with no connection, served from the local cache.

Because persistence is enabled, writes made while offline (including the WriteBatch
in createProduct and chat messages sent through sendMessage) are stored locally by
the Firestore SDK and committed when the connection returns. The user is not blocked
and their work is not lost.

ConnectivityServiceViewModel wraps connectivity_plus and exposes a broadcast
Stream<bool>. ReportsDashboardView subscribes to this stream and to an initial
isConnected check, and shows an orange "Modo Offline: Mostrando datos en cache"
banner so the user knows whether the data is live or cached.

One limitation: atomic transactions (runTransaction, used by purchaseProduct and
donateProduct) need a live connection, because Firestore does not queue transactions
offline. A purchase attempted offline fails with a clear error instead of appearing
to succeed, which is the right behaviour for a payment. A retry queue for checkout is
left as future work.

---

## Local Storage Strategy

The Flutter app uses the shared_preferences package as its local storage layer,
wrapped in a single service called LocalStorageServiceModel. It is initialized at
startup from CacheConfigurationModel.initialize(), together with the Firestore
settings.
shared_preferences was chosen because the data the app needs to keep on the device
is small and structured: cached document snapshots, a product draft, a list of
pending actions, the user's favorites, and the last selected category. This does not
justify a full embedded database, and shared_preferences keeps every read and write
asynchronous so the UI isolate is not blocked.
LocalStorageServiceModel stores three kinds of data:

Cached reads. Product lists, individual product details, categories and the
current user are saved as JSON entries. Each entry is wrapped with a cachedAt and
expiresAt timestamp, so the service can tell whether cached data is still fresh.
Each data type has its own time-to-live: ten minutes for product lists, fifteen
for product details, thirty for the user profile and twenty-four hours for
categories.
User preferences. The last category the user selected is stored as a plain string
and restored the next time the home screen loads.
Offline work. A product draft and a list of pending actions are stored so that
work done offline is not lost. The pending actions list supports adding, updating,
removing and de-duplicating entries by a dedupe key.

The pending actions list is what makes offline writes possible, and it is described
in more detail in the Eventual Connectivity section below.

Multi-threading Strategy
Flutter runs Dart code on a single UI isolate driven by an event loop, so the app
does not use OS thread pools. Instead it relies on asynchronous, non-blocking I/O and
parallel future composition so the UI isolate is never blocked.
Every Firebase call in FirebaseFirestoreServiceViewModel and
FirebaseAuthServiceViewModel is async/await. Network and disk work is handled off the
UI by the platform, and the event loop keeps rendering frames while requests are in
flight.
The clearest example is ProductViewModel.loadHomeData(). The home screen needs four
independent reads: the current user, the trending products, the product tags and the
sync state. Instead of awaiting them one after another, they are launched together
with Future.wait, so the four requests overlap and the screen's loading time depends
on the slowest request rather than the sum of all four. ActivityView._loadData() uses
the same pattern to fetch the user document and the user's products at once.
ConnectivityServiceViewModel and the Firestore service both expose broadcast Streams,
so connectivity changes and sync-state updates are delivered asynchronously and
several widgets can listen without polling.
The pending-actions sync also runs without blocking the UI: it is started with
unawaited(syncPendingActions()) when the device reconnects, so the queue is replayed
in the background while the rest of the app keeps responding. For CPU-bound work,
Flutter's compute() helper, which spawns a separate isolate, would be the right tool,
but the current aggregation is light enough that it is not needed yet.


## Multi-threading / Concurrency Strategy

Flutter operates on a single UI isolate driven by an event loop. Instead of spawning multiple OS threads, our concurrency strategy focuses on asynchronous parallel I/O and strict write-blocking to prevent UI thread lockups and duplicate backend operations.

1. **Parallel Loading (I/O Concurrency):**
   Instead of fetching required collections sequentially, we use `Future.wait`. For example, `ProductViewModel.loadHomeData()` loads the current user, the product list, categories, and sync state in parallel. This drastic reduction in wait time prevents independent database reads from blocking each other.

2. **Write Single-Flight Guards (In-memory Concurrency Control):**
   To prevent concurrency bugs caused by users double-tapping buttons before a network request resolves, `ProductViewModel`, `UserViewModel`, and `ChatViewModel` maintain small in-memory write key sets. If a duplicate operation (like favorite, follow, purchase, or donate) is triggered while the first one is running, the concurrent duplicate call is immediately rejected.

3. **Background Sync:** `FirebaseFirestoreServiceModel` syncs the persisted offline queue automatically using an `_isSyncing` boolean flag to prevent duplicate concurrent sync loops running at the same time.


## Caching Strategy

The app utilizes an advanced two-layer caching mechanism to reduce redundant database reads, lower latency, and provide a seamless offline experience.

1. **Explicit Application-Level Cache (Primary):**
   Data fetched from Firebase is cached locally with strictly enforced Time-To-Live (TTL) expiration policies. 
   * **Product list:** 10 minute TTL.
   * **Product detail:** 15 minute TTL.
   * **Categories:** 24 hour TTL.
   * **Current user profile & favorites:** 30 minute TTL.

   *Behavior:* Fresh cached data is returned to the View immediately to achieve 0ms load times. Concurrently, the Model layer triggers a background network refresh to update the cache. If the network request fails, the app safely falls back to the stale cached data. 

2. **Cache Invalidation:**
   The cache is actively invalidated based on user actions. For example, when a user successfully creates, deletes, purchases, or donates a product, the cache is immediately invalidated so stale, unavailable listings are not shown.

3. **Implicit Firestore Cache (Secondary):**
   In `main.dart`, we maintain `persistenceEnabled: true`. This serves as a secondary fallback layer ensuring that documents completely outside the app's primary caching logic (such as chat messages or previous profile views) remain accessible if the user loses connectivity abruptly.
The caching strategy has three layers.
The first layer is the Firestore persistent disk cache, configured in
CacheConfigurationModel. Firestore keeps an on-device copy of every document the app
reads, so repeated reads of the catalog, profile or activity can be served without
the network.
The second layer is the app's own cache inside LocalStorageServiceModel. Product
lists, product details, categories and the current user are stored as JSON in
shared_preferences, each entry tagged with a cachedAt and an expiresAt timestamp.
When a screen loads, the product view model reads this cache first: if cached data
exists it is shown immediately, and a ProductCacheState tells the UI whether the data
is still fresh or may be out of date while the network refresh runs in the
background. This gives the user instant content instead of an empty screen, and the
per-type time-to-live (ten minutes for product lists, fifteen for details,
twenty-four hours for categories, thirty minutes for the user) keeps stale data from
living forever.
The third layer is in-memory view-model state. Once a screen has its data, tag
filtering and search run on the in-memory list through filterProducts, with no
network or disk access, so filtering is instant as the user types.
When data changes, the cache is kept consistent: creating a product adds it to the
cached list, and invalidateProduct removes a product from both the detail cache and
the list cache.
---

## Multi-threading Strategy

Flutter runs Dart code on a single UI isolate driven by an event loop, so the app
does not use OS thread pools. Instead it relies on asynchronous, non-blocking I/O and
parallel future composition so the UI isolate is never blocked.

Every Firebase call in FirebaseFirestoreServiceViewModel and
FirebaseAuthServiceViewModel is async/await. Network and disk work is handled off the
UI by the platform, and the event loop keeps rendering frames while requests are in
flight.

In ActivityView._loadData(), the user document and the user's products are fetched at
the same time with Future.wait, instead of one after the other. The two independent
network requests overlap, so the screen's loading time depends on the slower request
rather than the sum of both.

ConnectivityServiceViewModel exposes a broadcast Stream, so connectivity events are
delivered asynchronously and several widgets can listen without polling.

Some screens, such as HomeView._load(), still await requests one by one. For
CPU-bound work, Flutter's compute() helper, which spawns a separate isolate, would be
the right tool, but the current dashboard aggregation is light enough that it is not
needed yet.

# Repositories 
- Kotlin: [Jmi205/SwappIO-Kotlin](https://github.com/Jmi205/SwappIO-Kotlin)
- Dart + Flutter [k-alvarezr/SwappIO-Flutter](https://github.com/k-alvarezr/SwappIO-Flutter.git)