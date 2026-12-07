# Paradise Nursery Shopping Application

## Project Overview
Paradise Nursery is a dynamic e-commerce web application built with React and Redux Toolkit for an online houseplant shop. Users can explore categorized houseplants, view plant details (images, names, descriptions, and prices), add items to their shopping cart, and manage cart quantities with real-time subtotal and total cost calculations.

## Key Features
- **Landing Page:** Welcoming introduction to Paradise Nursery with company background (`AboutUs`) and a "Get Started" button leading to the product catalog.
- **Product Catalog (`ProductList`):** Displays houseplants organized into distinct categories (such as Aromatic Plants, Medicinal Plants, and Air-Purifying Plants) with images, descriptions, pricing, and dynamic "Add to Cart" buttons that disable once an item is added.
- **Navigation Bar:** Persistent header with links to the Landing Page, Product Listing, and Shopping Cart featuring a live badge showing the total number of items in the cart.
- **Shopping Cart (`CartItem`):** Allows users to increment or decrement item quantities, remove items, view individual item subtotals, calculate the overall cart total, continue shopping, or proceed to checkout.
- **State Management (`CartSlice`):** Uses Redux Toolkit to manage cart items, quantities, and total counts across components.

## Technologies Used
- React
- Redux Toolkit (`@reduxjs/toolkit`, `react-redux`)
- JavaScript (ES6+)
- HTML5 & CSS3
- Vite
