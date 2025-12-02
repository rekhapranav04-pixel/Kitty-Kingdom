# 🐱 Kitty Kingdom - Cat Shop Website

A simple, fully functional e-commerce website for a cat shop built with HTML, CSS, and JavaScript. All data is stored in browser localStorage.

## Features

### Customer Features
- **Product Catalog**: Browse products by category (Cat Food, Cat Toys, Cat Things)
- **Shopping Cart**: Add items to cart, update quantities, remove items
- **Checkout**: Complete purchase with customer information
- **Payment Options**: Cash on Delivery, Credit/Debit Card, QR Code Payment
- **QR Code Generation**: Generate QR codes for payment verification
- **Bill Printing**: Print bills and receipts
- **User Authentication**: Register and login as customer

### Admin Features
- **Menu Management (CRUD)**:
  - Create new products
  - Read/View all products
  - Update product details
  - Delete products
- **Monthly Sales Report**:
  - View sales by month
  - Total revenue, orders, and items sold
  - Average order value
  - Export reports as JSON
- **Admin Authentication**: Secure admin login

## File Structure

```
Kitty Kingdom/
├── index.html          # Homepage with product catalog
├── admin.html          # Admin dashboard
├── cart.html           # Shopping cart page
├── checkout.html       # Checkout and payment page
├── css/
│   ├── style.css      # Main stylesheet
│   └── admin.css      # Admin-specific styles
├── js/
│   ├── auth.js        # Authentication system
│   ├── main.js        # Product display and main logic
│   ├── cart.js        # Cart management
│   ├── admin.js       # Admin CRUD operations
│   ├── payment.js     # Payment and billing
│   ├── reports.js     # Monthly sales reports
│   └── init.js        # Sample data initialization
├── images/            # Product images directory
└── README.md          # This file
```

## Getting Started

1. **Open the website**: Simply open `index.html` in your web browser
2. **Sample Data**: The website will automatically load sample products on first visit
3. **Admin Access**: 
   - Email: `admin@kittykingdom.com`
   - Password: `admin123`

## Usage

### For Customers

1. **Browse Products**: Navigate through categories or view all products
2. **Add to Cart**: Click on any product or use the "Add to Cart" button
3. **View Cart**: Click on "Cart" in the navigation
4. **Checkout**: Click "Pay Now" to proceed to checkout
5. **Complete Payment**: Fill in customer information and select payment method
6. **QR Code**: If selecting QR code payment, a QR code will be generated
7. **Print Receipt**: After payment, you can print the receipt

### For Admins

1. **Login**: Go to Admin page and login with admin credentials
2. **Manage Products**:
   - Click "Add New Product" to create products
   - Click "Edit" to modify existing products
   - Click "Delete" to remove products
3. **View Sales Reports**:
   - Select a month from the dropdown
   - Click "Generate Report" to view sales data
   - Click "Export Report" to download as JSON

## Data Storage

All data is stored in browser localStorage:
- **Products**: Product catalog
- **Cart**: Shopping cart items
- **Users**: Customer accounts
- **Sales**: Order history
- **Admin**: Admin credentials

**Note**: Data will be cleared if browser data is cleared. For production use, consider implementing a backend database.

## Payment System

The payment system is simulated for demonstration purposes:
- **Cash on Delivery**: Order is saved immediately
- **Credit/Debit Card**: Order is saved (no real payment processing)
- **QR Code**: QR code is generated with order information

For real payment processing, integrate with payment gateways like Stripe, PayPal, or Razorpay (requires backend).

## Technologies Used

- **HTML5**: Structure
- **CSS3**: Styling with modern design
- **JavaScript (ES6+)**: Functionality
- **QRCode.js**: QR code generation (CDN)
- **localStorage API**: Data persistence

## Browser Compatibility

Works on all modern browsers that support:
- ES6 JavaScript
- localStorage API
- CSS Grid and Flexbox

## Customization

### Adding Products
1. Login as admin
2. Click "Add New Product"
3. Fill in product details
4. Save

### Changing Tax Rate
Edit `js/cart.js` and `js/payment.js`:
```javascript
const taxRate = 0.10; // Change to your desired rate (e.g., 0.15 for 15%)
```

### Styling
Modify `css/style.css` and `css/admin.css` to customize colors, fonts, and layout.

## Sample Products

The website comes with 12 sample products across 3 categories:
- **Cat Food**: Premium cat food, treats
- **Cat Toys**: Interactive toys, feather wands, catnip toys
- **Cat Things**: Beds, carriers, litter boxes, scratching posts

## Future Enhancements

- Backend integration for persistent data storage
- Real payment gateway integration
- Image upload functionality
- Product search functionality
- Customer order history
- Email notifications
- Inventory management

## License

This project is open source and available for personal and commercial use.

## Support

For issues or questions, please check the code comments or modify as needed for your requirements.

---

**Enjoy shopping at Kitty Kingdom! 🐱**

