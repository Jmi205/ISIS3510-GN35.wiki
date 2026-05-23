# Value Proposition

SwappIO is a marketplace for vintage and second-hand clothing that helps users give clothes a second life through resale, donation, and circular consumption. The app reduces the friction of informal second-hand commerce by combining authentication, product listings, product details, direct buyer-seller chat, donation discovery, checkout simulation, user activity tracking, and offline-tolerant access.

The value proposition is supported by the implemented features across the sprints. Sprint 2 introduced the core marketplace and donation experience. Sprint 3 improved reliability under poor connectivity through Firestore offline persistence, connectivity detection, offline feedback, and restrictions for online-only actions. Sprint 4 strengthens the product by adding user insights, settings personalization, local caching, and performance-oriented improvements.

The implemented business questions help the team understand user behavior, app performance, product interest, and engagement. For example, the User Impact Dashboard provides personal transaction insight, while the Recently Viewed Products cache helps identify products that users return to and want to reconsider.

The revenue model remains aligned with the original proposal: SwappIO can monetize through transaction commissions on completed sales, optional logistics or pickup services, and premium visibility features such as promoted listings. The collected data about product views, searches, transactions, style tags, and user activity supports future decisions about promoted categories, pricing strategies, and marketplace optimization.

# Design, implement and justify micro-optimization strategies within the app

## Kotlin Micro-optimization Strategy

### Optimized Feature

The Kotlin subgroup selected the `HomeScreen` catalog flow for micro-optimization because it includes product list rendering, image loading, search interactions, filtering, product cards, and navigation to product details.

This screen was selected because it is one of the most frequently used screens in the app and because small inefficiencies in catalog loading or product rendering can affect the overall user experience.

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

| Business Questions | Type Question | Owner |
| :--- | :--- | :--- |
| ¿Cuántos milisegundos tarda la aplicación en cargar y renderizar el catálogo principal en el inicio de sesión? | Type 1 | Juan Delgado|
| ¿Cuántas transacciones atómicas fallan o son revertidas por errores de Firestore Batch durante el checkout por día? | Type 1 | Juan Delgado|
| ¿Cuáles son las 5 consultas de búsqueda más recientes realizadas y cacheadas por un usuario específico? | Type 2 | Juan Delgado |
| ¿Cuál es el monto total exacto de dinero ganado (ventas) y gastado (compras) por un usuario en su historial? | Type 2 | Juan Delgado |
| ¿Cuál es el estado de inventario actual ("AVAILABLE" o "SOLD") del producto que el usuario está visualizando? | Type 2 | Juan Delgado |
| ¿Qué porcentaje de usuarios activos utiliza el interruptor para cambiar al "Dark Mode" en los primeros 3 días tras el registro? | Type 3 | Juan Delgado |
| ¿Cuántos mensajes directos se intercambian en promedio en un chat antes de que el comprador ejecute el pago simulado? | Type 3 | Juan Delgado |
| ¿La implementación de restricciones numéricas y formateo de divisas en el formulario de creación reduce los errores de ingreso de datos? | Type 3 | Juan Delgado|
| ¿Cuáles son las etiquetas de estilo (`styleTags`) y condiciones más demandadas a nivel global en la plataforma durante el último mes? | Type 4 | Juan Delgado |
| ¿Cuál es el volumen total en dólares transaccionado por código postal para identificar las áreas con mayor densidad de comercio circular? | Type 4 | Juan Delgado |
| ¿La visualización métrica del "Impact Dashboard" aumenta el número de publicaciones mensuales de un usuario activo? | Type* | Juan Delgado |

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

This Flutter app and the native Android app are two implementations of the same
product. The feature list and business questions are shared; the implementation
strategies differ because Flutter and Android-native provide different tools.

### Business Questions
| Business Questions | Type Question | Owner |
| :--- | :--- | :--- |
| ¿Cuántos milisegundos tarda la aplicación en cargar y renderizar el catálogo principal en el inicio de sesión? | Type 1| Kevin Alvarez| 
| ¿Cuál es el estado de inventario actual ("AVAILABLE" o "SOLD") del producto que el usuario está visualizando? | Type 2| Pablo Urbina| 
| ¿La implementación de restricciones numéricas y formateo de divisas en el formulario de creación reduce los errores de ingreso de datos? | Type 3 | Sprint 2 | Catalina Alvarez| 
| ¿Cuáles son las etiquetas de estilo (styleTags) y condiciones más demandadas a nivel global en la plataforma durante el último mes? | Type 4 | Kevin Alvarez| 
| ¿Cuántas transacciones atómicas fallan o son revertidas por errores de Firestore Batch durante el checkout por día? | Type 1| Pablo Urbina| 
| ¿Cuáles son las 5 consultas de búsqueda más recientes realizadas y cacheadas por un usuario específico? | Type 2 | Kevin Alvarez| 
| ¿Cuántos mensajes directos se intercambian en promedio en un chat antes de que el comprador ejecute el pago simulado? | Type 3 | Catalina Alvarez| 
| ¿Cuál es el volumen total en dólares transaccionado por código postal para identificar las áreas con mayor densidad de comercio circular? | Type 4 | Pablo Urbina| 
| ¿Cuál es el monto total exacto de dinero ganado (ventas) y gastado (compras) por un usuario en su historial? | Type 2| Catalina Alvarez| 
| ¿Qué porcentaje de usuarios activos utiliza el interruptor para cambiar al "Dark Mode" en los primeros 3 días tras el registro? | Type 3 | Pablo Urbina| 
| ¿La visualización métrica del "Impact Dashboard" aumenta el número de publicaciones mensuales de un usuario activo? | Type 4 | Kevin Alvarez |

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

The Flutter app implements an explicit app-level local storage abstraction in the Model layer through the `LocalStorageServiceModel`. While Firestore provides implicit offline persistence, relying solely on it is insufficient for strict control over device resources. 

* **Implementation:** The app utilizes `SharedPreferences` isolated strictly within `LocalStorageServiceModel`. 
* **Persisted Data:** The local storage persists the product draft, pending offline actions (such as product creation and favorite toggles), and cached read models without storing sensitive credentials.
* **Eventual Connectivity Sync:** The local storage maintains an offline queue for eventual connectivity. Pending actions are safely queued and managed by this service, and `FirebaseFirestoreServiceModel` automatically syncs this queue in the background when connectivity returns.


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