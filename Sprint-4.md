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
#### Sprint 2 BQs
* *What are the current available products in the marketplace?*
* *Who is the owner/seller of a specific item, and where is it located?*

#### Sprint 3 BQs
* *How can a user securely purchase an item and ensure it is immediately taken off the market?*
* *How can buyers and sellers communicate directly to resolve doubts before a transaction?*

#### Sprint 4 BQs
* *What is the total financial and environmental impact of a specific user (total spent vs. total earned)?*
* *What were the user's most recent search interests?*
* *How can a user customize their application experience (theme and notifications)?*

## Eventual Connectivity Strategy(ies)
1. **Optimistic UI & Persistent Cache:** We globally enabled **Firestore Persistent Cache**. This allows the app to serve previously fetched data (like the home feed) without an internet connection. For simple writes (like sending a chat message), the UI updates immediately (Optimistic UI) while Firestore handles the background queuing, syncing the data the moment the connection is restored.
2. **Background Queuing for Complex Writes:** For operations involving binary files (e.g., uploading a new product with images to Firebase Storage), we implemented Android **WorkManager**. When offline, the app saves the image URIs locally and enqueues an `UploadProductWorker` with a `NetworkType.CONNECTED` constraint. This guarantees that the user's effort is not lost, and the upload will execute transparently as soon as the OS detects a stable connection, even if the app is closed.

## Local storage Strategy(ies).
* **Implementation:** We use DataStore to save user configurations such as the "Dark Mode" toggle and "Push Notifications" status. 
* **Justification:** DataStore runs entirely on Kotlin Coroutines and exposes data as a reactive `Flow`. This guarantees that all read and write operations to the local disk are performed asynchronously, ensuring the Main UI Thread is never blocked, which aligns perfectly with our Clean Architecture and reactive Compose UI.

## Multi-threading Strategy(ies).
* **Network Concurrency (I/O):** Instead of fetching data sequentially, we use `async` with `Dispatchers.IO` to launch parallel threads. This allows us to fetch both the "User Products" collection and the "User Purchases" collection from Firebase at the exact same time, drastically reducing loading times.
* **CPU Concurrency (Computational):** Once the data is retrieved, we use `withContext(Dispatchers.Default)` to switch to a CPU-optimized thread pool. Here, the app iterates through potentially hundreds of records to filter active listings and calculate mathematical totals (earnings/spent), completely offloading this heavy lifting from the UI thread.

## Caching Strategy(ies)
* **Implementation:** We created a local `search_cache` table with a DAO that automatically stores the user's search queries and retrieves the top 5 most recent ones using a Kotlin `Flow`.
* **Justification:** While DataStore is great for key-value preferences, Room provides a robust, relational local database capable of sorting and querying structured data. This caching strategy vastly improves UX by providing zero-latency search suggestions the moment the user opens the search bar, while simultaneously reducing redundant read requests and bandwidth usage from our Firebase backend.
