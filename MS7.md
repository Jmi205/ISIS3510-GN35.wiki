### MS7

## 1. Value Proposition Enhancement
Swappio strengthens its value proposition by integrating both smart features and Context-Aware System (CAS) features into the user experience. This allows the application to go beyond functioning as a basic second-hand clothing marketplace, since it can deliver a more personalized, efficient, and relevant experience for users who want to buy, sell, or donate clothes. These features increase the practical value of the solution by improving decision-making, reducing user effort, and adapting the service to real usage contexts.
### 1.1 How do the smart features help generate value?
The smart features help Swappio generate value by making the platform more intelligent and personalized. Instead of showing the same content to all users, the application can use data such as preferences, previous interactions, size, style, budget, and location to recommend more relevant items and donation opportunities. This improves the discovery process, reduces the time and effort required to find useful options, and increases the probability of successful matches between users and garments.

In addition, smart features can improve trust and usability. For example, they can support fair price suggestions, highlight relevant listings, and help identify unusual or suspicious behavior in the platform. In this sense, smart features do not only add technological sophistication, but also improve the quality of the experience by transforming data into practical support for user decisions. As a result, Swappio becomes more useful and attractive than a conventional marketplace, since it offers a more efficient and personalized interaction.
### 1.2 How do the CAS features help generate value?
The CAS features help Swappio generate value by allowing the application to adapt its behavior according to the context of the user. Rather than providing a static experience, the system can respond to contextual information such as location, browsing behavior, interaction history, and preferred pickup or donation areas. This makes the platform more relevant in real situations, because the content and suggestions presented to the user can change depending on their needs and environment.

For example, the application can prioritize nearby clothing items, recommend donation points that are more convenient to access, or notify users when products aligned with their interests become available in their area. This contextual adaptation reduces friction, improves convenience, and increases the perceived usefulness of the solution. Therefore, CAS features generate value by making the experience more dynamic, adaptive, and aligned with the everyday reality of users, which helps Swappio stand out from less responsive and less personalized alternatives.
## 2. UI UX Design Foundations

### 2.1 Color Palette

Swappio uses a balanced palette of teal, green, and earthy accent tones to communicate trust, sustainability, clarity, and warmth. Instead of relying only on green, the palette combines cooler tones with a warmer accent color to make the interface feel more modern, distinctive, and less repetitive.

The main colors used in the interface are:

- Golden Earth — #A37429
- Dark Teal — #074F57
- Cerulean — #077187
- Muted Teal — #74A57F
- Celadon — #9ECE9A

Cerulean (#077187) works as the main interactive color. It is used in important buttons, selected navigation states, and highlighted actions because it feels fresh, modern, and trustworthy. Dark Teal (#074F57) reinforces structure and credibility, making it useful for stronger emphasis, headers, and high-importance UI areas. Golden Earth (#A37429) adds warmth and personality to the brand, helping the app feel more human and memorable instead of looking like a generic marketplace.

The softer tones, Muted Teal (#74A57F) and Celadon (#9ECE9A), support the sustainability message of the app and are suitable for secondary backgrounds, supportive cards, tags, and lighter visual elements. Together, these colors create a visual identity that feels calm, premium, and community-oriented while still reflecting the circular fashion purpose of the solution.

<img width="400" height="400" alt="colores" src="https://github.com/user-attachments/assets/26669f13-9b7d-4371-82b9-269b4291bc71" />


### 2.2 Typography

The main typeface used in Swappio is Plus Jakarta Sans. This font was selected because it feels clean, modern, and approachable, while remaining highly readable on mobile screens. Since the app combines marketplace interactions, profile management, and donation information, the typography needed to support both clarity and a polished visual identity.

Different font weights are used to create a clear hierarchy across the interface:

- Bold and Extra Bold are used for titles, prices, section headers, and key calls to action.
- Medium is used for labels, tabs, and interface controls.
- Regular is used for descriptions, metadata, supporting text, and secondary information.

This hierarchy helps users scan the interface quickly and understand what information is most important at each moment. For example, product prices, charity names, and main actions must stand out immediately, while supporting details such as locations, tags, and descriptions should remain readable without competing for attention.

Plus Jakarta Sans also works well with the Liquid Glass visual style because its clean geometric shapes balance the softness of gradients, blur, and translucent surfaces. This makes the overall interface feel elegant but still usable, which is especially important in a mobile app with content-heavy screens such as product listings, seller profiles, and charity detail pages.


<img width="320" height="320" alt="swappio_typography_hierarchy" src="https://github.com/user-attachments/assets/294cfc0a-fc5b-49b4-9dbe-4cb4071d2e40" />

### 2.3 Icons and Images

In this section, we define the visual standards for the icons and images used in the project application. Our goal is to ensure a cohesive, intuitive, and aesthetically pleasing user experience (UX), facilitating navigation and highlighting the main content.

#### Iconography

Our iconography is guided by principles of minimalism, clarity, and universal recognition, aiming to reduce the user's cognitive load.

* **Main Navigation:** We use thin outline icons for inactive elements and apply a solid fill along with our primary accent color (teal) to indicate the active tab or high-priority actions (such as the central "+ Sell" button).
<img width="869" height="279" alt="image" src="https://github.com/user-attachments/assets/5d13ea73-6ef0-45c2-ad76-965a95b292e7" />


* **Actions and Interaction:** For secondary actions and element management, we employ industry-standard glyphs (hearts for favorites, gears for settings, back arrows). These maintain a uniform size and adequate contrast against the background.
<img width="486" height="184" alt="image" src="https://github.com/user-attachments/assets/be1a4678-82cb-4eac-84fd-3935fdcb0fa3" />


#### Images

The treatment of images in the interface is designed to yield prominence to the content, maintaining a clean and orderly structure.

* **Product Images and Cards:** Item photographs are presented with clean backgrounds (light grays or whites) inside cards with rounded corners. We apply soft, blurred shadows behind the cards to create a subtle depth effect that separates the content from the application's background.
<img width="280" height="669" alt="image" src="https://github.com/user-attachments/assets/75acdf20-f61d-411a-b38d-2250dfd9215d" />


* **Avatars and Profiles:** To represent users and organizations uniformly and build trust, we standardize all profile pictures using circular masks.
<img width="280" height="726" alt="image" src="https://github.com/user-attachments/assets/5fb885a5-2c12-497a-aa03-8f626b8ed5f8" />

### 2.4 Navigational Patterns

Project Specification: Swappio Mobile App

**Visual Style:** Liquid Glass / Glassmorphism. High background blur (frosted glass effect), soft colorful gradients, thin translucent borders, and high-gloss UI elements.

#### Persistent Header
Present on all screens. Includes:

**Left:** "Back" button (chevron icon).

**Center:** Brand name "Swappio" + Logo Icon + Dynamic Page Title.

**Right:** Notification Bell icon (with active state indicator).

#### Persistent Footer (Navigation Bar)

5-icon layout in this specific order:

1. Home | 2. Donate | 3. Sell | 4. Chat | 5. Profile

## Pages

### Core Pages (5 Screens)

**Home (Marketplace):** A vertical scrolling feed of clothing "Offers."
- Components: Search bar, Category filters, Product cards (displaying photo, price, and seller name).

**Donating Page:** A directory of local Bogotá charities.
- Components: Charity cards displaying: Name, Location, Mission Statement, and "Items Needed" tags (e.g., Children, Women, Winter).

**Sell (Form):** A clean input interface for listing items.
- Fields: Multi-photo uploader, Price input, Size selector (S, M, L, XL), Condition (New, Good, Fair), and Description text box.

**Chat Section:** Inbox for price negotiations and inquiries.
- Components: List of active conversations showing User Avatar, Name, and Snippet of the last message.

**Profile:** User dashboard and account management.
- Components: User photo/name, "My Balance" display, and navigation links to: My Purchases, My Listings, Favorites, and Settings.

### Secondary & Detail Pages (6 Screens)

**Product Details:** Expanded view of a marketplace item with full description and "Buy/Message" buttons.

**Charity Details:** Deep dive into a charity’s impact, contact info, and drop-off locations in Bogotá.

**Notifications:** A chronological list of alerts (sales, likes, or messages).

**Purchased Products:** History of items the user has bought.

**Selling Products (My Listings):** Management view of the items the user currently has for sale.

**Favorite Products:** A curated grid of items the user has "saved."

**Buyer Profile:** Important information about buyer.

**Maps Drop-off:** Interactive maps, to see user location and drop-off points available for a item.

## 3. Mockups 2X Views

### View 1
<img width="226" height="888" alt="image" src="https://github.com/user-attachments/assets/7b80c9e8-cb61-4510-9625-0c3daf51c4fe" />

### View 2
<img width="298" height="1010" alt="image" src="https://github.com/user-attachments/assets/4eb4c151-f0e5-476a-998a-ff2acfb35306" />

### View 3
<img width="304" height="916" alt="image" src="https://github.com/user-attachments/assets/62ea8132-497f-4c14-9261-f73c4ac64fc4" />

### View 4
<img width="343" height="873" alt="image" src="https://github.com/user-attachments/assets/a964e94b-b50d-4640-a485-6f2101f6a841" />

### View 5
<img width="350" height="886" alt="image" src="https://github.com/user-attachments/assets/b625e043-6580-49e5-8447-4621556f5569" />


### View 6
<img width="292" height="950" alt="image" src="https://github.com/user-attachments/assets/64f3b51b-b984-4694-8d90-d7f8525ecfe2" />

### View 7
<img width="290" height="1018" alt="image" src="https://github.com/user-attachments/assets/4d21d829-0e11-49ca-95b9-ef245ec5159b" />


### View 8
<img width="294" height="770" alt="image" src="https://github.com/user-attachments/assets/c27ae8b9-ba7b-408e-a71a-81fc31d02b49" />


### View 9
<img width="296" height="680" alt="image" src="https://github.com/user-attachments/assets/18d79e62-e855-480f-a4ce-0d3f76f2d36d" />


### View 10
<img width="288" height="842" alt="image" src="https://github.com/user-attachments/assets/c92e66fd-462a-4495-82de-b1579906e27d" />

### View 11
<img width="294" height="980" alt="image" src="https://github.com/user-attachments/assets/27ad7e42-4472-4872-ac92-d1eceb48d9ca" />


### View 12
<img width="292" height="772" alt="image" src="https://github.com/user-attachments/assets/1ec28d50-688e-4623-a1cd-7c88ca4066f8" />

### Links Mockups
Figma Final Mockup: https://www.figma.com/design/DJuaMqowMRGUZeDt9oPZO0/ReWereable?node-id=0-1&t=Bq7NxyJSZqz0yWmk-1


Interactive Prototype: https://www.figma.com/proto/DJuaMqowMRGUZeDt9oPZO0/ReWereable?node-id=1-2&t=OIGDuiQgEljfgOCI-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2
