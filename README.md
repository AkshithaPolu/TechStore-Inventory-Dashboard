# TechStore-Inventory-Dashboard
### **Project Overview**
The TechStore Inventory Dashboard is a responsive, multi-page frontend web application designed to simulate an admin inventory management system for a retail store. The application enables administrators to manage products, analyze inventory metrics, and monitor business insights using pure HTML, CSS, and JavaScript (ES6+), without any frameworks. This project emphasizes real-world dashboard behavior, clean UI design, modular JavaScript architecture, and persistent client-side state management using localStorage.
### **Objectives**
-  Build a professional admin dashboard UI using core frontend technologies
-  Demonstrate JavaScript ES6+ concepts such as modules, destructuring, and async/await
-  Integrate an external REST API for data fetching
-  Implement client-side persistence using localStorage
-  Create a responsive layout suitable for desktop and mobile devices
-  Simulate real-world inventory and analytics workflows
### **Problem Statement** 
Retail teams require a lightweight and intuitive interface to manage inventory and gain insights without relying on complex backend systems.
The challenge was to build a frontend-only solution that:
-  Fetches product data from an external API
-  Allows admins to add, delete, and manage products
-  Persists data across page reloads
-  Displays meaningful inventory and analytics statistics
-  Works seamlessly across multiple pages
### **Application Pages**
1. Dashboard
   -  Displays total products and total inventory value
   -  Add new products using a form
   -  Delete products dynamically
   -  Reload products directly from the API
   -  Clear local storage instantly
   -  Automatically updates statistics in real time
2. Products Page (products.html)
   -  Displays a clean, read-only product inventory table
   -  Allows product deletion
   -  Shares data with dashboard via localStorage
   -  Reflects changes made on the dashboard
3. Analytics Page (analytics.html)
   -  Displays computed business insights:
    1. Total products
    2. Total inventory value
    3. Low stock items
    4. Number of product categories
    5. Average product price
    6. Average stock per product
    7. Most expensive product
    8. Cheapest product
   - All analytics are derived dynamically from stored data
### **Key Features**
1.  Product Management
 -   Add and delete products dynamically
 -   Persistent state across pages
2.  Inventory Statistics
  -  Real-time calculation of totals and averages
3.  API Integration
 - Fetches initial data from DummyJSON API
 - Reload products on demand
4.  Local Storage Management
 - Clear stored data instantly
 - Shared state across all pages
5.  Client-Side Persistence
 -  Uses localStorage to maintain data on refresh
6.  Responsive Design
 -  Built using CSS Grid and Flexbox
 -  Mobile-friendly layout
### **Technologies Used**
-  HTML5 – Semantic structure and accessibility
-  CSS3 – Responsive layouts, Grid, Flexbox, CSS variables
-  JavaScript (ES6+)
  1. Invoked Function Expression module pattern
  2. Object destructuring
  3. Arrow functions
  4. Event delegation
  5. Async/Await & Fetch API
-  DummyJSON API – Mock backend data source
-  Local Storage API – Client-side state persistence
### **Application Flow**
-  On page load, data is retrieved from localStorage
-  If no stored data exists, products are fetched from the API
-  Dashboard allows CRUD-like operations (Add/Delete)
-  Changes persist across all pages
-  Analytics page computes real-time metrics from stored data
