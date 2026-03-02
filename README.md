# Hardbooks 📚

Hardbooks is a modern e-commerce web application dedicated to selling **hardcopy books**. It provides a clean public storefront, secure checkout, and robust dashboards for both users and admins.

---

## 🚀 Features

### 1️⃣ Public Website (User Side)
- **Navigation Bar**: Logo, Home, About, Cart, Login/Profile  
- **Landing Page**: Hero section with featured books  
- **Books Section**: Search bar, categories, and grid layout  
- **Book Detail Page**: Cover, title, author, description, price, add-to-cart  
- **Cart Page**: Quantity management, subtotal, total, checkout flow  
- **Checkout Page**: Delivery details form + order summary with payment integration  

### 2️⃣ Authentication Flow
- Login & Signup pages with email, password, and profile setup  
- After login: Navbar updates to show avatar + username with dropdown menu (Profile, Orders, Tracking, Support, Logout)  

### 3️⃣ User Dashboard
- Sidebar navigation: Overview, Books, Orders, Account  
- Purchased books and activity tracking  
- Search, filters, and pagination  

### 4️⃣ Admin Dashboard
- Separate admin login  
- Overview with stats (Pending, Shipped, Delivered)  
- Charts for site traffic and book metrics  
- Manage books (add, edit, delete, suspend)  
- Orders management with search and filters  
- Admin account settings  

---

## 🎨 Design System
- **Typography**: Inter font with clear hierarchy (H1, H2, Body, Small)  
- **Colors**:  
  - Pure Black `#000000`  
  - Charcoal `#1C1C1C`  
  - Antique Gold `#C5A253`  
  - Metallic Gold `#D4AF37`  
  - Bright Gold `#FFD700`  
  - Champagne `#F7E7CE`  
- **Spacing**: 8px system, 12px card radius, soft shadows  
- **Components**: Buttons, Cards, Inputs, Sidebar items, Pagination, Dropdown  

---

## 📂 Project Structure
- Public Website Pages  
- Authentication Pages  
- User Dashboard  
- Admin Dashboard  
- Component Library  
- Style Guide  

---

## ⚙️ Installation
```bash
git clone https://github.com/yourusername/hardbooks.git
cd hardbooks
npm install
npm run dev
