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

