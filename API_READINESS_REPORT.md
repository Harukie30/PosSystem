# Admin Dashboard API Readiness Report

## Overview
This document outlines the current state of the admin dashboard and what needs to be changed before integrating API calls.

## ✅ Current State Analysis

### 1. Dashboard Page (`src/app/dashboard/page.tsx`)

**Mock Data:**
- `salesData` - Hardcoded sales statistics (today, week, month, year)
- `recentTransactions` - Hardcoded transaction list
- `productMovements` - Hardcoded product movement stats

**State Management:**
- ✅ Loading state implemented (`isLoading`)
- ✅ Skeleton loading components present
- ❌ No error handling
- ❌ No API call structure

**What Needs to Change:**
1. Replace `salesData` with API call: `GET /api/dashboard/sales-summary?period={day|week|month|year}`
2. Replace `recentTransactions` with API call: `GET /api/dashboard/recent-transactions`
3. Replace `productMovements` with API call: `GET /api/dashboard/product-movements`
4. Add error state handling
5. Add error boundary or error display

**Currency Display Issue:**
- Line 142, 163, 184, 205: Using `₱${amount}` - should be `₱${amount}` (template literal syntax is correct)

---

### 2. Products Page (`src/app/products/page.tsx`)

**Mock Data:**
- `mockProducts` - Hardcoded product list
- `mockMovements` - Hardcoded product movement history

**State Management:**
- ✅ Loading state implemented
- ✅ Search functionality (client-side filtering)
- ✅ Add product dialog (form only, no API call)
- ❌ No error handling
- ❌ No API call structure

**What Needs to Change:**
1. Replace `mockProducts` with API call: `GET /api/products`
2. Replace `mockMovements` with API call: `GET /api/products/movements`
3. Implement `handleAddProduct` to call: `POST /api/products`
4. Add update/delete product functionality (currently missing)
5. Add error handling for API failures
6. Move search to server-side or keep client-side (decision needed)

**Potential Conflicts:**
- Cashier page uses `localStorage.getItem("cashierProducts")` - need to sync with admin products API
- Consider using same API endpoint for both admin and cashier

---

### 3. Reports Page (`src/app/reports/page.tsx`)

**Mock Data:**
- `mockReports` - Hardcoded reports by period (day, week, month, year)
- `inventoryReport` - Hardcoded inventory alerts

**State Management:**
- ✅ Loading state implemented
- ✅ Period selector (day, week, month, year)
- ✅ Export button (no functionality)
- ❌ No error handling
- ❌ No API call structure

**What Needs to Change:**
1. Replace `mockReports` with API call: `GET /api/reports/sales?period={period}`
2. Replace `inventoryReport` with API call: `GET /api/reports/inventory`
3. Implement export functionality: `GET /api/reports/export?period={period}&format={csv|pdf}`
4. Add error handling
5. Add date range picker (optional enhancement)

---

### 4. Sales Page (`src/app/sales/page.tsx`)

**Mock Data:**
- `mockSalesData` - Hardcoded sales transactions by period

**State Management:**
- ✅ Loading state implemented
- ✅ Period selector
- ✅ Search functionality (client-side)
- ✅ Export button (no functionality)
- ❌ No error handling
- ❌ No API call structure

**What Needs to Change:**
1. Replace `mockSalesData` with API call: `GET /api/sales?period={period}`
2. Implement search on server-side or keep client-side
3. Implement export: `GET /api/sales/export?period={period}`
4. Add pagination (if transactions exceed 100+)
5. Add error handling

---

### 5. Header Component (`src/components/header.tsx`)

**Current State:**
- ✅ Logout button with loading state
- ❌ Logout uses `setTimeout` simulation
- Hardcoded "Store Name" text

**What Needs to Change:**
1. Replace logout simulation with API call: `POST /api/auth/logout`
2. Add store name from API: `GET /api/store/info` or from user context
3. Add error handling for logout failures
4. Clear authentication tokens/cookies on logout

---

### 6. Sidebar Component (`src/components/sidebar.tsx`)

**Current State:**
- ✅ Navigation links working
- ✅ Active state highlighting
- No changes needed for API integration

---

## ⚠️ Potential Conflicts & Issues

### 1. localStorage Usage
- **Cashier Page**: Uses `localStorage` for products (`cashierProducts`) and categories (`productCategories`)
- **Kitchen Page**: Uses `localStorage` for orders (`kitchenOrders`)
- **Admin Dashboard**: Does NOT use localStorage (uses mock data)

**Conflict Resolution:**
- When admin updates products via API, cashier page won't see changes (uses localStorage)
- **Solution**: Replace localStorage in cashier with API calls, or implement sync mechanism

### 2. Data Synchronization
- Admin dashboard and cashier page need to share product data
- Kitchen orders need to sync with cashier checkout
- **Solution**: Use same API endpoints for both admin and cashier

### 3. Authentication
- No authentication check in admin pages
- No token management
- **Solution**: Add authentication middleware/context

### 4. Error Handling
- No error boundaries
- No error state displays
- No retry mechanisms
- **Solution**: Add comprehensive error handling

---

## 📋 Recommended API Endpoints

### Dashboard
- `GET /api/dashboard/sales-summary?period={period}` - Sales statistics
- `GET /api/dashboard/recent-transactions?limit={n}` - Recent transactions
- `GET /api/dashboard/product-movements` - Product movement stats

### Products
- `GET /api/products` - List all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product
- `PUT /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product
- `GET /api/products/movements` - Product movement history

### Reports
- `GET /api/reports/sales?period={period}` - Sales report
- `GET /api/reports/inventory` - Inventory report
- `GET /api/reports/export?period={period}&format={format}` - Export report

### Sales
- `GET /api/sales?period={period}&page={n}&limit={n}` - List sales
- `GET /api/sales/:id` - Get single sale
- `GET /api/sales/export?period={period}` - Export sales

### Auth
- `POST /api/auth/login` - Login
- `POST /api/auth/logout` - Logout
- `GET /api/auth/me` - Get current user

### Store
- `GET /api/store/info` - Get store information

---

## 🔧 Required Changes Before API Integration

### 1. Create API Service Layer
Create a centralized API service file:
```
src/lib/api/
  - client.ts (API client with axios/fetch)
  - products.ts
  - dashboard.ts
  - reports.ts
  - sales.ts
  - auth.ts
```

### 2. Add Error Handling
- Create error boundary component
- Add error state to all pages
- Add retry mechanisms

### 3. Add Authentication Context
- Create auth context/provider
- Add token management
- Add protected route wrapper

### 4. Replace Mock Data
- Replace all `mock*` constants with API calls
- Update state management to use API responses
- Add proper TypeScript interfaces for API responses

### 5. Update Loading States
- Keep existing skeleton loaders
- Add loading states for mutations (create/update/delete)

### 6. Add Pagination
- For products, sales, and reports pages
- Implement infinite scroll or page-based pagination

### 7. Sync Cashier & Admin
- Replace localStorage in cashier with API calls
- Ensure both use same product endpoints

---

## ✅ What's Already Good

1. ✅ Loading states with skeletons implemented
2. ✅ Component structure is clean and modular
3. ✅ TypeScript types are defined
4. ✅ UI components are reusable
5. ✅ Responsive design implemented
6. ✅ Search functionality (can be moved to server-side)

---

## 🚀 Next Steps

1. **Create API service layer** - Centralized API client
2. **Add authentication** - Auth context and protected routes
3. **Replace mock data** - Start with dashboard, then products, then reports/sales
4. **Add error handling** - Error boundaries and error states
5. **Sync cashier page** - Replace localStorage with API calls
6. **Test integration** - Ensure all pages work with real API

---

## 📝 Notes

- All pages currently use `setTimeout` to simulate API delays - these should be replaced with actual API calls
- Currency formatting uses `₱${amount}` - ensure API returns numeric values
- Date formatting is done client-side - ensure API returns ISO dates or timestamps
- No pagination implemented - consider adding for large datasets

