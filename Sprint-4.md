# Value Proposition

# Design, implement and justify micro-optimization strategies within the app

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
* **Offline Uploads (Eventual Connectivity):** Ability to queue new product listings when there is no internet connection.


#### Sprint 4 (Current)
* **User Impact Dashboard (Stats):** A concurrent dashboard calculating total earnings, spending, and active listings.
* **App Settings Management:** A settings screen to toggle Dark Mode and Notifications using modern local storage.
* **Recent Searches (Caching):** An offline-first search history feature that provides instant, zero-latency search suggestions.


## Business Questions

| Business Questions | Type Question | Owner |
| :--- | :--- | :--- |
| ¿Cuántos milisegundos tarda la aplicación en cargar y renderizar el catálogo principal en el inicio de sesión? | Type 1 | Juan Delgado|
| ¿Cuántas transacciones atómicas fallan o son revertidas por errores de Firestore Batch durante el checkout por día? | Type 1 | Juan Delgado|
| ¿Qué porcentaje de las tareas encoladas por WorkManager (subidas offline) se completan exitosamente al recuperar la conexión? | Type 1 | Juan Delgado|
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
1. **Optimistic UI & Persistent Cache:** We globally enabled **Firestore Persistent Cache**. This allows the app to serve previously fetched data (like the home feed) without an internet connection. For simple writes (like sending a chat message), the UI updates immediately (Optimistic UI) while Firestore handles the background queuing, syncing the data the moment the connection is restored.
2. **Background Queuing for Complex Writes:** For operations involving binary files (e.g., uploading a new product with images to Firebase Storage), we implemented Android **WorkManager**. When offline, the app saves the image URIs locally and enqueues an `UploadProductWorker` with a `NetworkType.CONNECTED` constraint. This guarantees that the user's effort is not lost, and the upload will execute transparently as soon as the OS detects a stable connection, even if the app is closed.

## Local storage Strategy(ies).
* **Implementation:** We use DataStore to save user configurations such as the "Dark Mode" toggle and "Push Notifications" status. 
* **Justification:** DataStore runs entirely on Kotlin Coroutines and exposes data as a reactive `Flow`. This guarantees that all read and write operations to the local disk are performed asynchronously, ensuring the Main UI Thread is never blocked, which aligns perfectly with our Clean Architecture and reactive Compose UI.

## Multi-threading Strategy(ies).
* **Network Concurrency (I/O):** Instead of fetching data sequentially, we use `async` with `Dispatchers.IO` to launch parallel threads. This allows us to fetch both the "User Products" collection and the "User Purchases" collection from Firebase at the exact same time, drastically reducing loading times.
* **CPU Concurrency (Computational):** Once the data is retrieved, we use `withContext(Dispatchers.Default)` to switch to a CPU-optimized thread pool. Here, the app iterates through potentially hundreds of records to filter active listings and calculate mathematical totals (earnings/spent), completely offloading this heavy lifting from the UI thread.

## Caching Strategy(ies)


<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sprint 4 - Flutter App</h1>
<hr>
<h2>Value Proposition</h2>
<p>SwappIO is a marketplace for vintage and second-hand clothing. The value proposition
for the Flutter app is based on the features and business questions that are actually
implemented.</p>
<p>For buyers and sellers, the app turns informal resale into a guided flow:
authenticated identity, product detail with seller information, direct buyer-seller
chat, and a checkout with a simulated payment gateway.</p>
<p>Transaction integrity is central. Purchases and donations run as Firestore
transactions and batched writes that update the product status, the buyer and seller
balances, and the user's listings and purchases arrays as a single atomic operation.
A purchase either fully completes or fully fails, so the catalog can never show an
item as both available and already paid for.</p>
<p>The app stays usable under poor connectivity, which is the real context of a mobile
marketplace used on the street or in transit. Firestore offline persistence lets
users keep browsing the catalog and their activity, and writes are queued and synced
automatically when the connection returns.</p>
<p>The Impact Dashboard turns app usage into insight. Charts built with fl_chart show
feature usage, category demand versus supply, and screen performance.</p>
<p>Revenue model: SwappIO is transaction-based, taking a commission on each completed
sale processed through the payment gateway, with optional promoted listings. The
data already collected (transaction volume, styleTags demand, and activity per area)
is the data needed to set commissions and decide which categories or zones to
promote, which is what the dashboard measures.</p>
<hr>
<h2>Micro-optimization Strategies</h2>
<p>OWNER: ___________</p>
<p>Pending. The deliverable requires, for each optimization, in this order:</p>
<ol>
<li>Profiling tool result before the optimization (screenshot).</li>
<li>The code snippet of the optimization.</li>
<li>Profiling tool result after the optimization (screenshot).</li>
</ol>
<p>Tool to use: Flutter DevTools (Performance / CPU profiler / Timeline).</p>
<p>Optimization candidate already found in the code: HomeView._load() awaits its three
Firebase calls (getCurrentUser, getTags, getTrendingProducts) one after another.
Changing them to run in parallel with Future.wait should reduce the initial load
time of the home screen. This connects with the business question about catalog
render time at login.</p>
<p>Fill in below, one block per optimization:</p>
<p>Optimization 1 - [name]</p>
<ul>
<li>Feature affected:</li>
<li>Before (profiling): screenshot + measured value (for example, load time in ms)</li>
<li>Implementation: code before / code after</li>
<li>After (profiling): screenshot + measured value</li>
<li>Result:</li>
</ul>
<hr>
<h2>Functionalities and Design Details</h2>
<h3>Features</h3>
<p>The features below are grouped by sprint. The team member who implemented each one
is noted in brackets. Fill in the names (Catalina, Pablo, Kevin) before submitting.</p>
<p>Sprint 2</p>
<ul>
<li>User Authentication [ ___ ]: registration and login through Firebase
Authentication (FirebaseAuthServiceViewModel).</li>
<li>Home Feed and Catalog [ ___ ]: browse available second-hand items, with tag
filtering and in-memory search (HomeView).</li>
<li>Product Details [ ___ ]: item condition, images, description and seller
information (ProductDetailView, SellerProfileView).</li>
<li>User Profile [ ___ ]: user information and profile picture (ProfileView).</li>
<li>Direct Chat System [ ___ ]: real-time buyer-seller messaging (ChatListView,
ChatDetailView, ChatViewModel).</li>
<li>Add Product Form [ ___ ]: listing form with image selection, input validation and
currency formatting (AddProductView, SellView).</li>
</ul>
<p>Sprint 3</p>
<ul>
<li>Checkout and Payment Simulation [ ___ ]: checkout flow with a mocked payment
gateway (MockPaymentGatewayViewModel).</li>
<li>Atomic Purchase Processing [ ___ ]: purchaseProduct runs a Firestore runTransaction
that debits the buyer, credits the seller, marks the product as sold, and updates
both users' purchases and listings arrays in one atomic operation.</li>
<li>Atomic Donation Processing [ ___ ]: donateProduct runs a Firestore runTransaction
that marks the product as donated, links it to the charity, and updates the
owner's listings.</li>
<li>Offline-tolerant Listing Creation [ ___ ]: createProduct uses a Firestore
WriteBatch. With offline persistence enabled, a listing created without connection
is queued locally and committed when the connection returns.</li>
</ul>
<p>Sprint 4</p>
<ul>
<li>Impact / Reports Dashboard [ ___ ]: ReportsDashboardView shows bar, pie and table
visualizations with fl_chart and reacts to connectivity changes, showing an offline
banner.</li>
<li>Connectivity-aware UI [ ___ ]: ConnectivityServiceViewModel exposes a broadcast
Stream&lt;bool&gt; of online/offline status that views subscribe to.</li>
<li>App Settings Management [ ___ ]: pending, see the Local Storage section.</li>
</ul>
<p>This Flutter app and the native Android app are two implementations of the same
product. The feature list and business questions are shared; the implementation
strategies differ because Flutter and Android-native provide different tools.</p>
<h3>Business Questions</h3>
<p>OWNER: ___________</p>
<p>Pending. The deliverable asks for the business questions to be listed here and
marked by sprint (2, 3 or 4). Copy the relevant rows from the shared Business
Questions table and add the sprint for each one:</p>

Business Question | Type | Sprint
-- | -- | --
  |   |  


<p>If the Flutter app uses the same business questions as the shared table, say so and
still list them here with their sprint.</p>
<hr>
<h2>Eventual Connectivity Strategy</h2>
<p>The Flutter app uses Firestore offline persistence as its main eventual connectivity
mechanism, together with connectivity feedback in the UI.</p>
<p>In main.dart, before the app starts, Firestore is configured with
persistenceEnabled set to true and cacheSizeBytes set to
Settings.CACHE_SIZE_UNLIMITED. Every document already fetched (catalog, profile,
activity, chats) stays readable with no connection, served from the local cache.</p>
<p>Because persistence is enabled, writes made while offline (including the WriteBatch
in createProduct and chat messages sent through sendMessage) are stored locally by
the Firestore SDK and committed when the connection returns. The user is not blocked
and their work is not lost.</p>
<p>ConnectivityServiceViewModel wraps connectivity_plus and exposes a broadcast
Stream&lt;bool&gt;. ReportsDashboardView subscribes to this stream and to an initial
isConnected check, and shows an orange "Modo Offline: Mostrando datos en cache"
banner so the user knows whether the data is live or cached.</p>
<p>One limitation: atomic transactions (runTransaction, used by purchaseProduct and
donateProduct) need a live connection, because Firestore does not queue transactions
offline. A purchase attempted offline fails with a clear error instead of appearing
to succeed, which is the right behaviour for a payment. A retry queue for checkout is
left as future work.</p>
<hr>
<h2>Local Storage Strategy</h2>
<p>OWNER: ___________ (cross-platform parity teammate)</p>
<p>Pending. The planned approach is shared_preferences for small key-value config such
as the Dark Mode and Notifications toggles, since these are small flat values that
do not need a database. This has to exist on both platforms.</p>
<p>To fill in once merged:</p>
<ul>
<li>Package used:</li>
<li>What is stored:</li>
<li>Implementation: code snippet</li>
<li>Justification: why this mechanism, and how it keeps the UI thread free.</li>
</ul>
<p>Note: the Flutter app already keeps data on disk through the Firestore offline cache
described in the Eventual Connectivity and Caching sections. That cache is itself a
form of local storage managed by the SDK, but the graded requirement is the settings
storage above.</p>
<hr>
<h2>Multi-threading Strategy</h2>
<p>Flutter runs Dart code on a single UI isolate driven by an event loop, so the app
does not use OS thread pools. Instead it relies on asynchronous, non-blocking I/O and
parallel future composition so the UI isolate is never blocked.</p>
<p>Every Firebase call in FirebaseFirestoreServiceViewModel and
FirebaseAuthServiceViewModel is async/await. Network and disk work is handled off the
UI by the platform, and the event loop keeps rendering frames while requests are in
flight.</p>
<p>In ActivityView._loadData(), the user document and the user's products are fetched at
the same time with Future.wait, instead of one after the other. The two independent
network requests overlap, so the screen's loading time depends on the slower request
rather than the sum of both.</p>
<p>ConnectivityServiceViewModel exposes a broadcast Stream, so connectivity events are
delivered asynchronously and several widgets can listen without polling.</p>
<p>Some screens, such as HomeView._load(), still await requests one by one. This is the
candidate for the micro-optimization section above. For CPU-bound work, Flutter's
compute() helper, which spawns a separate isolate, would be the right tool, but the
current dashboard aggregation is light enough that it is not needed yet.</p>
<hr>
<h2>Caching Strategy</h2>
<p>The caching strategy has two layers.</p>
<p>The primary layer is the Firestore persistent disk cache. As set in main.dart,
Firestore keeps an on-device copy of every document the app reads. Repeated reads of
the catalog, profile or activity are served from this cache instead of the network,
which reduces latency and data usage and makes the app usable offline. This is the
same mechanism used by the eventual connectivity strategy.</p>
<p>The secondary layer is in-memory view-model state. Stateful views such as HomeView
load their data once in initState and keep it in fields (_products, _tags,
_favoriteIds). Tag filtering and search then work on this in-memory list:
_filteredProducts recomputes locally with no network or disk access, so filtering is
instant as the user types.</p>
<p>One limitation: a dedicated recent-searches cache, meaning the user's last search
queries kept across app launches, is planned and depends on the same
shared_preferences work as the Local Storage section. Right now search filtering is
fast but the history of past searches is not persisted.</p>
<hr>
<h2>TEAM TODO - delete this section before submission</h2>
<ul>
<li>Micro-optimization: run Flutter DevTools, capture before screenshots, implement
the optimization, capture after screenshots, paste code snippets. Owner: ______</li>
<li>Business Questions: list the BQs with their sprint (2, 3, 4). Owner: ______</li>
<li>Local Storage: implement shared_preferences settings, then fill the section and
add the code snippet. Owner: ______</li>
<li>App Settings feature line: update once Local Storage is done.</li>
<li>Recent searches cache: optional, depends on Local Storage.</li>
<li>Re-check the finished sections against the final code before the deadline.</li>
<li>Match the formatting of the Android section.</li>
<li>Fill in the [ ___ ] name brackets in the Features section.</li>
<li>Remove the OWNER lines and this TEAM TODO section before submitting.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>

