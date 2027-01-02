# **E-commerce Website — Project Plan**

## **Overview**

React + Vite + Tailwind web application for customers to browse products, create an account, log in, view product details, add products to their wishlist and shopping cart, and manage their orders using a JSON file + `localStorage` (no backend).

The application provides a simple and user-friendly shopping experience with multiple pages, attractive product displays, and easy navigation. Users can explore different product categories, save their favourite products, and view their order information.

**Time budget:** 3 hours/week for 15 weeks.

## **Pages & Wireframes**

- **Splash Screen** (`Splash Screen.png`): Display the e-commerce application logo, app name, attractive background, tagline, and loading animation. It introduces the application before navigating to the login screen.
- **Login Screen** (`Login Screen.png`): Display email/username field, password field, login button, forgot password option, and sign-up link. Users can enter their login details to access the application. For this frontend prototype, authentication can be simulated without a backend.
- **Home Page** (`Home Screen.png`): Display a navigation bar, search bar, product categories, featured products, new arrivals, product cards, wishlist icon, and shopping cart icon. Users can browse available products and search for their favourite items.
- **Product Details Page** (`Product Details Screen.png`): Display product image, product name, price, description, category, available sizes or colours, quantity selector, wishlist button, and "Add to Cart" button. Users can view complete product information before adding an item to their cart.
- **Wishlist Page** (`Wishlist Screen.png`): Display saved products, product images, product names, prices, remove-from-wishlist option, and "Move to Cart" button. Users can save their favourite products and access them whenever needed.
- **Shopping Cart Page** (`Shopping Cart Screen.png`): Display selected products, product images, names, quantity controls, individual prices, remove option, subtotal, and checkout button. Users can review and update their selected products before placing an order.
- **Order Summary Page** (`Order Summary Screen.png`): Display selected products, product quantities, subtotal, delivery charges, discount amount, and final total amount. Users can review the complete price breakdown before confirming their order.
- **Order Details Page** (`Order Details Screen.png`): Display order ID, ordered products, product quantities, delivery address, payment method, order date, total amount, and order status. Users can view their order information after confirming the purchase.

## **Folder Structure**

```plaintext
ecommerce/
│
├── src/
│   ├── data/
│   │   ├── products.json
│   │   ├── users.json
│   │   └── orders.json
│   │
│   ├── components/
│   │   ├── Navbar.jsx
│   │   ├── Footer.jsx
│   │   ├── ProductCard.jsx
│   │   ├── SearchBar.jsx
│   │   ├── CategoryFilter.jsx
│   │   ├── WishlistItem.jsx
│   │   ├── CartItem.jsx
│   │   ├── OrderSummary.jsx
│   │   └── OrderDetails.jsx
│   │
│   ├── pages/
│   │   ├── SplashPage.jsx
│   │   ├── LoginPage.jsx
│   │   ├── HomePage.jsx
│   │   ├── ProductDetailsPage.jsx
│   │   ├── WishlistPage.jsx
│   │   ├── CartPage.jsx
│   │   ├── OrderSummaryPage.jsx
│   │   └── OrderDetailsPage.jsx
│   │
│   ├── utils/
│   │   └── storage.js
│   │
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
│
├── public/
│   └── images/
│
└── package.json
```

## **Data Model (Product)**

- `id`
- `name`
- `description`
- `price`
- `image`
- `category`
- `rating`
- `stock`
- `discount`
- `color`
- `size`

## **Data Model (User)**

- `id`
- `name`
- `email`
- `password`
- `phone`
- `address`

*For a frontend-only demonstration, use sample accounts rather than storing real passwords.*

## **Data Model (Wishlist)**

- `id`
- `productId`
- `name`
- `price`
- `image`
- `category`

## **Data Model (Cart)**

- `id`
- `productId`
- `name`
- `price`
- `quantity`
- `image`
- `subtotal`

## **Data Model (Order)**

- `orderId`
- `userId`
- `products[]`
- `deliveryAddress`
- `paymentMethod`
- `subtotal`
- `deliveryCharge`
- `discount`
- `totalAmount`
- `orderDate`
- `status`

## **Build Order**

1. **Setup:** Create a React + Vite project, configure Tailwind CSS, add JSON sample product data, create the folder structure, and implement the `localStorage` helper.
2. **Splash Screen:** Design the application logo, app name, tagline, background, and loading screen. Add navigation to the login page.
3. **Login Screen:** Create email and password input fields, login button, forgot password option, and sign-up link. Implement simple frontend demo login validation.
4. **Home Page:** Display product cards, product images, product names, prices, search bar, category filters, featured products, and navigation options.
5. **Product Details Page:** Display complete product information, product images, description, price, size or colour selection, quantity selector, wishlist option, and add-to-cart functionality.
6. **Wishlist Page:** Allow users to add favourite products, view saved products, remove products from the wishlist, and move products to the shopping cart.
7. **Shopping Cart Page:** Display selected products, update product quantities, remove items, calculate subtotal, and show the checkout option.
8. **Order Summary Page:** Display selected products, quantities, subtotal, delivery charges, discounts, and final payable amount. Add an option to confirm the order.
9. **Order Details Page:** Display order ID, product information, delivery address, payment method, order date, and order status after order confirmation.
10. **Polish:** Improve the overall UI design, add responsive layouts for mobile and desktop, test navigation and shopping functionality, and implement basic keyboard and ARIA accessibility.

## **Risks & Mitigations**

- **Cart data loss:** Use `localStorage` to save cart items even after refreshing or reopening the application.
- **Wishlist data loss:** Store wishlist products in `localStorage` so saved products remain available.
- **Invalid login details:** Add basic frontend validation for email and password fields.
- **Invalid product quantity:** Prevent users from selecting zero or negative quantities and restrict quantities based on available stock.
- **Product availability:** Display stock information and prevent adding unavailable products to the cart.
- **Incorrect order calculation:** Automatically calculate subtotal, delivery charges, discounts, and final payable amount.
- **Duplicate wishlist items:** Check whether a product already exists in the wishlist before adding it.
- **Order data loss:** Store confirmed order information in `localStorage` and provide JSON export/import backup.
- **Scope creep:** Avoid real payment gateway integration, real-time delivery tracking, backend development, and advanced authentication. Focus on the main shopping features.

## **Expected Outcome**

A responsive and user-friendly e-commerce website where customers can explore products, log in using a demo account, view detailed product information, save favourite products in their wishlist, add products to their shopping cart, review their order summary, and view their order details.

The application will provide a simple online shopping experience with attractive UI design, smooth page navigation, product management, and local data storage.

**Technology Stack:** React.js, Vite, Tailwind CSS, JavaScript, JSON, localStorage, and React Router.