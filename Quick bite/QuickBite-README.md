# QuickBite - Online Food Ordering Website

A comprehensive, responsive web application for online smart food delivery with a modern user interface and complete functionality for browsing restaurants, managing cart, and tracking orders.

## 🌟 Features

### Core Functionality

- **Restaurant & Menu Listing**: Browse restaurants with detailed menus including images, descriptions, and prices
- **Advanced Search & Filtering**: Filter by cuisine type, dietary preferences, price range, and search by keywords
- **Shopping Cart Management**: Add/remove items, adjust quantities, and view order totals
- **Secure Checkout Process**: Complete order form with customer details and payment options
- **Real-time Order Tracking**: Visual progress tracking from order confirmation to delivery/pickup
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices using Bootstrap 5

### User Experience Features

- **Smooth Navigation**: Fixed navigation bar with smooth scrolling to sections
- **Interactive Cart**: Dynamic cart updates with item quantity controls
- **Order Management**: Real-time status updates and order history
- **Visual Feedback**: Success/error notifications and loading states
- **Dietary Information**: Clear labeling for vegetarian, vegan, and gluten-free options

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Custom styling with animations and responsive design
- **JavaScript (ES6+)**: Modern JavaScript with DOM manipulation
- **jQuery**: Simplified DOM operations and event handling
- **Bootstrap 5**: Responsive grid system and UI components
- **Font Awesome**: Icon library for enhanced UI

## 📁 Project Structure

```
FoodOrderingWebsite/
├── index.html              # Main HTML file
└── README.md             # Project documentation
```

## 🚀 Getting Started

### Prerequisites

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection (for CDN resources)

### Installation

1. Clone or download the project files
2. Open `index.html` in a web browser
3. No additional setup required - all dependencies are loaded via CDN

### Local Development

For local development with live server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (if you have live-server installed)
live-server

# Using PHP
php -S localhost:8000
```

## 📖 Usage Guide

### 1. Browsing Restaurants

- Scroll to the "Popular Restaurants" section
- Click on any restaurant card to view its specific menu
- Use the rating and delivery time information to make decisions

### 2. Searching and Filtering

- Use the search bar to find specific restaurants or dishes
- Apply filters for cuisine type (Italian, Chinese, Indian, Mexican, Fast Food)
- Filter by dietary preferences (Vegetarian, Vegan, Gluten-Free)
- Filter by price range (Budget $, Moderate $$, Premium $$$)

### 3. Adding Items to Cart

- Click "Add to Cart" on any menu item
- Use the "+" button on item cards for quick addition
- View cart by clicking the cart icon in the navigation

### 4. Managing Cart

- Open cart modal to review items
- Adjust quantities using +/- buttons
- Remove items using the trash icon
- View running total with automatic calculation

### 5. Placing Orders

- Click "Proceed to Checkout" from the cart
- Fill in delivery information
- Choose between delivery ($2.99 fee) or pickup (free)
- Select payment method (card or cash on delivery)
- Complete the order to start tracking

### 6. Order Tracking

- Navigate to the "Order Tracking" section
- View real-time progress of your orders
- See status updates: Confirmed → Preparing → Ready/Out for Delivery → Delivered/Completed

## 🎨 Design Features

### Color Scheme

- Primary: Teal (`#1abc9c`) - energetic and appetizing
- Secondary: Gray (`#2c3e50`) - professional and trustworthy
- Accent: Golden (`#f39c12`) - premium and warm
- Success: Green (`#27ae60`) - positive actions
- Danger: Red (`#e74c3c`) - alerts and removals

### Typography

- Primary Font: Segoe UI, system fonts for readability
- Font Weights: 400 (regular), 500 (medium), 700 (bold)
- Responsive font sizes for different screen sizes

### Animations & Interactions

- Hover effects on cards and buttons
- Smooth scrolling navigation
- Fade-in animations for content loading
- Pulse animation for active order status
- Transform effects on interactive elements

## 📱 Responsive Design

### Breakpoints

- **Mobile**: < 576px
- **Tablet**: 576px - 768px
- **Desktop**: > 768px

### Mobile Optimizations

- Collapsible navigation menu
- Touch-friendly button sizes
- Optimized cart and modal layouts
- Simplified order tracking display
- Responsive image sizing

## 💻 Code Structure

### HTML Organization

- Semantic HTML5 elements
- Bootstrap utility classes for rapid development
- Modular sections for easy maintenance
- Accessible form elements with proper labels

### CSS Architecture

- CSS custom properties for theme consistency
- Modular styles organized by components
- Media queries for responsive behavior
- Animation definitions and keyframes

### JavaScript Functionality

- Modular function organization
- ES6+ features (arrow functions, template literals, destructuring)
- Event delegation for dynamic content
- Local storage simulation for data persistence
- Async operations simulation for order tracking

## 🔧 Customization

### Adding New Restaurants

```javascript
const newRestaurant = {
  id: 7,
  name: "Restaurant Name",
  cuisine: "cuisine-type",
  rating: 4.5,
  deliveryTime: "20-25 min",
  priceRange: "moderate",
  image: "image-url",
  featured: false,
};
restaurants.push(newRestaurant);
```

### Adding New Menu Items

```javascript
const newMenuItem = {
  id: 11,
  restaurantId: 1,
  name: "Item Name",
  description: "Item description",
  price: 15.99,
  category: "category",
  dietary: ["vegetarian"],
  image: "image-url",
  popular: false,
};
menuItems.push(newMenuItem);
```

### Modifying Styles

Edit `css/style.css` to customize:

- Color schemes via CSS custom properties
- Animation timings and effects
- Layout and spacing
- Typography settings

## 📊 Data Structure

### Restaurant Object

```javascript
{
    id: number,
    name: string,
    cuisine: string,
    rating: number,
    deliveryTime: string,
    priceRange: "budget"|"moderate"|"premium",
    image: string,
    featured: boolean
}
```

### Menu Item Object

```javascript
{
    id: number,
    restaurantId: number,
    name: string,
    description: string,
    price: number,
    category: string,
    dietary: array,
    image: string,
    popular: boolean
}
```

### Order Object

```javascript
{
    id: number,
    items: array,
    customer: object,
    orderType: "delivery"|"pickup",
    paymentMethod: "card"|"cash",
    status: string,
    timestamp: Date,
    total: number
}
```

## 🚀 Performance Optimizations

- **Image Optimization**: Using Unsplash URLs with specific dimensions
- **Lazy Loading**: Images load as needed
- **Debounced Search**: Reduces API calls during typing
- **Efficient DOM Updates**: Minimal redraws and reflows
- **CDN Resources**: Fast loading of external libraries

## 🔒 Security Considerations

- **Input Validation**: Form validation for all user inputs
- **XSS Prevention**: Proper HTML escaping in dynamic content
- **Data Sanitization**: Clean user input before processing
- **Secure Forms**: Proper form structure and validation

## 🐛 Browser Compatibility

- **Chrome**: 90+ ✅
- **Firefox**: 88+ ✅
- **Safari**: 14+ ✅
- **Edge**: 90+ ✅
- **Mobile Browsers**: iOS Safari, Chrome Mobile ✅

## 📈 Future Enhancements

- **Dark Mode Support**: User can switch between light and dark themes
- **AI Chatbot**: Help users place orders faster with conversational interface
- **Voice Ordering**: Hands-free food ordering

- **Backend Integration**: Connect to real restaurant APIs
- **User Authentication**: Login/signup functionality
- **Payment Gateway**: Integrate with Stripe/PayPal
- **Geolocation**: Location-based restaurant filtering
- **Push Notifications**: Order status updates
- **Reviews & Ratings**: Customer feedback system
- **Loyalty Program**: Points and rewards system
- **Admin Dashboard**: Restaurant management interface

## 🤝 Contributing

1. Fork the project
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## 👨‍💻 Team Members

- Pramith S (Roll No: 2462126)
- Nethra (Roll No: 2462119)
- Manojkarthick (Roll No: 2462112)






## 🙏 Acknowledgments

- **Bootstrap**: For the responsive framework
- **Font Awesome**: For the icon library
- **Unsplash**: For high-quality food images
- **jQuery**: For simplified JavaScript operations
- **Google Fonts**: For typography options

## 📞 Support

If you have any questions or need help with the project:

1. Check the documentation above
2. Open an issue on GitHub
3. Contact the maintainer

---

⭐ **Star this repository if you found it helpful!** ⭐
# LnT-Project4
