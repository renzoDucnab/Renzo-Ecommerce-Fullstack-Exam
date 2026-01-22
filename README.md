# E-Commerce Exam Full Stack Application

### TECH STACK

## Backend API
- Framework: Laravel 8.0
- Database: MySQL
- Authentication: Laravel Sanctum (Token Based)
- Hosting: Shared Hosting (Hostinger)
- Cors: Laravel CORS Package

## Frontend
- Framework: React.js 19.x
- HTTP Client: Axios
- Routing: React Router DOM
- State Management: React Context & Hooks
- Hosting: Vercel

### API OVERVIEW

## Base URL
https://blueviolet-sparrow-635566.hostingersite.com/api/

## Authentication Endpoints
- POST /api/register - User registration
- POST /api/login - User login
- POST /api/logout - User logout (requires token)

## Product Endpoints
- GET /api/products - Get all product (paginated)
- GET /api/products/{id} - Get single product
- POST /api/product - Create product (admin only)
- PUT /api/product/{id} - Update product (admin only)
- DELETE /api/product/{id} -Delete product (admin only)

## Cart Endpoints
- GET /api/cart - Get user's cart items
- POST /api/cart/add - Add item to cart
- PUT /api/cart/update/{id} - Update cart item quantity
- DELETE /api/cart/remove/{id} - Remove item from cart
- DELETE /api/cart/clear - Clear all item in the cart

## Orders Endpoints
- GET /api/orders - Get user's orders
- GET /api/orders/{id} - Get single order
- POST /api/orders - Create order from cart

## User Details Endpoint
- GET /api/user - Get user details

## How Frontend Connects to Backend

1. User submits login/register form
2. Frontend send request credentials to '/api/login'  or 'api/register'
3. Backend returns sanctum token response upon successfull authentication
4. Frontend stores token in the localstorage
5. Token is attached to all subsequent API requests via Bearer Token

### DEPLOYMENT DETAILS

## Backend Deployment (Laravel)
Host: Shared Hosting (Hostinger)
URL: https://blueviolet-sparrow-635566.hostingersite.com

Steps:
1. Upload Laravel files to public_html directory
2. Add .htaccess to to the public_html directory to connect to Laravel public directory
3. Configure .env with database credentials
4. Configure Cors in config/cors.php with frontend URLs
5. Test the API endpoints using Postman or Browser to ensure if working.

## Frontend Deployment (React)
Host: Vercel
URL: https://ecomreact-mu.vercel.app

Steps:
1. Push code changes to Github
2. Connect to Github repository to Vercel
3. Configure build settings
4. Set .env variable API_URL = https://blueviolet-sparrow-635566.hostingersite.com/api/
5. Enable automatic deployments on git push

### TEST ACCOUNT CREDENTIALS

## Admin User
Email: testadmin@gmail.com
Password: password123

## Regular User
Email: testuser@gmail.com
Password: password123