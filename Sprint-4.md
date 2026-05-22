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

### Juan Delgado 
#### Sprint 2 BQs (Core Marketplace & Identity)
* **Product Discovery:** What are all the current available vintage and second-hand items listed on the marketplace?
* **Item Details:** What is the specific price, condition, size, and stylistic description of a selected product?
* **Seller Context:** Who is the owner of a specific item, what is their location, and how can a buyer identify them?
* **User Identity:** How can a user securely authenticate and manage their session within the application?
* **Profile & Assets:** What is the user's current account balance and basic profile information?

#### Sprint 3 BQs (Transactions & Communication)
* **Transaction Execution:** How can a buyer securely simulate a payment and process the checkout for a specific item?
* **Inventory Consistency:** How does the system guarantee that a purchased item is instantly removed from the public catalog (status changed to "SOLD") to prevent double-spending?
* **Purchase Tracking:** How do we atomically link a successful transaction to the buyer's historical purchase record?
* **Peer-to-Peer Negotiation:** How can buyers and sellers communicate in real-time within the app to negotiate prices or clarify item details?
* **Data Quality Assurance:** How do we guarantee that new product listings meet platform standards before hitting the database (e.g., minimum price restrictions, text lengths, currency formatting)?

#### Sprint 4 BQs (Analytics, Offline-First, & UX)
* **Financial Impact:** What is the total monetary value a specific user has earned from completed sales?
* **Consumer Spending:** What is the total amount of money a specific user has spent on the platform?
* **Active Engagement:** How many active, unsold listings does a user currently manage?
* **Search Optimization (UX):** What are the user's most recent search queries, and how can we display them instantly without querying the network?
* **Resilience (Eventual Connectivity):** How can the system guarantee that a user's effort to create a new listing is successfully published even if their internet connection drops during the process?
* **User Preferences:** What are the user's local settings regarding UI themes (Dark Mode) and push notifications?## Eventual Connectivity Strategy(ies)
1. **Optimistic UI & Persistent Cache:** We globally enabled **Firestore Persistent Cache**. This allows the app to serve previously fetched data (like the home feed) without an internet connection. For simple writes (like sending a chat message), the UI updates immediately (Optimistic UI) while Firestore handles the background queuing, syncing the data the moment the connection is restored.
2. **Background Queuing for Complex Writes:** For operations involving binary files (e.g., uploading a new product with images to Firebase Storage), we implemented Android **WorkManager**. When offline, the app saves the image URIs locally and enqueues an `UploadProductWorker` with a `NetworkType.CONNECTED` constraint. This guarantees that the user's effort is not lost, and the upload will execute transparently as soon as the OS detects a stable connection, even if the app is closed.

## Local storage Strategy(ies).
* **Implementation:** We use DataStore to save user configurations such as the "Dark Mode" toggle and "Push Notifications" status. 
* **Justification:** DataStore runs entirely on Kotlin Coroutines and exposes data as a reactive `Flow`. This guarantees that all read and write operations to the local disk are performed asynchronously, ensuring the Main UI Thread is never blocked, which aligns perfectly with our Clean Architecture and reactive Compose UI.

## Multi-threading Strategy(ies).
* **Network Concurrency (I/O):** Instead of fetching data sequentially, we use `async` with `Dispatchers.IO` to launch parallel threads. This allows us to fetch both the "User Products" collection and the "User Purchases" collection from Firebase at the exact same time, drastically reducing loading times.
* **CPU Concurrency (Computational):** Once the data is retrieved, we use `withContext(Dispatchers.Default)` to switch to a CPU-optimized thread pool. Here, the app iterates through potentially hundreds of records to filter active listings and calculate mathematical totals (earnings/spent), completely offloading this heavy lifting from the UI thread.

## Caching Strategy(ies)

