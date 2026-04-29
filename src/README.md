# 🏙️ Street Sports - Product Display Component

A responsive Vue.js product display component featuring dynamic image switching, stock management, and shopping cart integration.

## ✨ Features

- 🎨 **Dynamic Product Display** - Shows product information with smooth image transitions
- 🔄 **Color Variant Selection** - Hover over color circles to change product images
- 📦 **Stock Management** - Automatically disables "Add to Cart" when out of stock
- 🚚 **Smart Shipping Calculator** - Shows free shipping for premium members
- 🛒 **Cart Integration** - Emits events to parent component for cart management
- 📱 **Responsive Design** - Works on desktop and mobile devices

## 🛠️ Technologies Used

- **Vue.js 3** - Progressive JavaScript Framework
- **Vue Composition API** - For better code organization
- **CSS3** - Custom styling with responsive design

## 📁 Project Structure
src/
├── components/
│ └── ProductDisplay.vue # Main product display component
├── assets/
│ └── images/ # Product images
│ ├── red-pexels-anderson-martinsz-17991180.jpg
│ └── blue-pexels-adarsh-mp-28752279.jpg
├── App.vue # Parent component (includes cart)
└── main.js # Application entry point

text

## 🚀 Installation

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/your-repo-name.git
cd your-repo-name
Install dependencies

bash
npm install
Run development server

bash
npm run dev
Open your browser

text
http://localhost:5173
💻 Usage
Basic Implementation
App.vue (Parent Component)

vue
<template>
  <ProductDisplay 
    :premium="isPremiumUser" 
    @add-to-cart="handleAddToCart" 
  />
</template>

<script setup>
import { ref } from 'vue'
import ProductDisplay from './components/ProductDisplay.vue'

const isPremiumUser = ref(true)

const handleAddToCart = (productId) => {
  console.log(`Product ${productId} added to cart`)
}
</script>
Component Props
Prop	Type	Required	Description
premium	Boolean	Yes	Determines if user gets free shipping
Component Events
Event	Payload	Description
add-to-cart	productId (Number)	Emitted when "Add to Cart" is clicked
🎯 Features in Detail
1. Color Variant Selection
Hover over red or blue circles to see different product images

Shows real-time changes without page refresh

2. Stock Management
Green circle indicates product is in stock

Red circle appears when quantity is 0

"Add to Cart" button automatically disables when out of stock

3. Dynamic Shipping
Premium users see "Free" shipping

Standard users see "$2.99" shipping

🔧 Customization
Adding New Product Variants
javascript
// In ProductDisplay.vue
const variants = ref([
  { 
    id: 2236, 
    color: 'yellow', 
    image: yellowImage, 
    quantity: 25 
  },
  // Add more variants here
]);
Modifying Product Details
javascript
const details = ref([
  'Premium quality material',
  'All-day comfort fit',
  'Breathable fabric'
]);
📝 Component API Reference
Data Properties
Property	Type	Description
product	String	Product name
brand	String	Brand name
selectedVariant	Number	Index of currently selected variant
details	Array	List of product specifications
Computed Properties
Property	Description
title	Combines brand + product name
image	Returns current selected variant's image
inStock	Checks if selected variant has quantity > 0
shipping	Calculates shipping based on premium status
🎨 Styling
The component uses custom CSS with:

Flexbox for layout

CSS transitions for smooth interactions

Responsive design for all screen sizes

Customizing Colors
Modify the color circles in the variants array or update the CSS .color-circle class.

📦 Building for Production
bash
npm run build
The build output will be in the dist directory.

🤝 Contributing
Fork the repository

Create your feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

👨‍💻 Author
Your Name - [Your GitHub Profile URL]

🙏 Acknowledgments
Images provided by Pexels

Vue.js team for the amazing framework

🐛 Known Issues
Images need to be in the correct path (src/assets/images/)

Ensure image file extensions match the imports

📞 Support
For support, email your-email@example.com or open an issue in the GitHub repository.

Made with ❤️ using Vue.js

text

---

## **Bonus: Shorter Version (If you prefer minimal)**

```markdown
# Street Sports - Product Display

Vue.js product display component with variant selection and cart integration.

## Quick Start

```bash
npm install
npm run dev
Features
Dynamic image switching on hover

Stock management with auto-disable

Premium shipping calculator

Responsive design

Usage
vue
<ProductDisplay :premium="true" @add-to-cart="handleAddToCart" />
Props
Prop	Type	Required
premium	Boolean	Yes
Events
Event	Payload
add-to-cart	productId
Project Structure
text
src/
├── components/ProductDisplay.vue
├── assets/images/
├── App.vue
└── main.js
License
MIT

text
