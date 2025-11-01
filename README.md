# ShopHub - Online Shopping Store

A modern, fully-functional e-commerce website built with Next.js 14, TypeScript, and Tailwind CSS.

## Features

✨ **Modern UI/UX**
- Clean, responsive design that works on all devices
- Beautiful product cards with hover effects
- Smooth transitions and animations

🛍️ **Shopping Features**
- Browse products by category
- Search functionality
- Detailed product pages with images and descriptions
- Add to cart functionality
- Shopping cart management (add, remove, update quantities)
- Complete checkout flow

🎨 **Design**
- Built with Tailwind CSS for modern styling
- Mobile-first responsive design
- Hero section with call-to-action
- Featured products showcase
- Category browsing

💾 **State Management**
- React Context API for cart state
- LocalStorage persistence for cart items
- Real-time cart count updates

## Tech Stack

- **Framework:** Next.js 14 (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **Images:** Next.js Image Optimization
- **State Management:** React Context API

## Getting Started

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager

### Installation

1. Install dependencies:
```bash
npm install
```

2. Run the development server:
```bash
npm run dev
```

3. Open [http://localhost:3000](http://localhost:3000) in your browser

### Build for Production

```bash
npm run build
npm start
```

## Project Structure

```
/vercel/sandbox/
├── app/                    # Next.js app directory
│   ├── cart/              # Shopping cart page
│   ├── checkout/          # Checkout page
│   ├── products/          # Products listing and detail pages
│   ├── layout.tsx         # Root layout with providers
│   └── page.tsx           # Home page
├── components/            # Reusable components
│   ├── Navbar.tsx         # Navigation bar
│   └── ProductCard.tsx    # Product card component
├── context/               # React context providers
│   └── CartContext.tsx    # Shopping cart context
├── data/                  # Mock data
│   └── products.ts        # Product catalog
├── types/                 # TypeScript type definitions
│   └── product.ts         # Product and cart types
└── public/                # Static assets
```

## Pages

- **Home (/)** - Hero section, categories, and featured products
- **Products (/products)** - Full product catalog with search and filters
- **Product Detail (/products/[id])** - Individual product page with add to cart
- **Cart (/cart)** - Shopping cart with quantity management
- **Checkout (/checkout)** - Order form and payment information

## Features in Detail

### Shopping Cart
- Add products to cart from any page
- Update quantities directly in cart
- Remove items individually or clear entire cart
- Persistent cart using localStorage
- Real-time total calculation with tax

### Product Catalog
- 12 sample products across multiple categories
- High-quality product images from Unsplash
- Product ratings and reviews
- Category filtering
- Search functionality

### Responsive Design
- Mobile-first approach
- Optimized for tablets and desktops
- Touch-friendly interface
- Adaptive navigation

## Deployment

This project is ready to deploy on Vercel:

1. Push your code to GitHub
2. Import the repository in Vercel
3. Deploy with one click

## License

This project is open source and available for personal and commercial use.

## Author

Samiullah - Online Shopping Store

---

Built with ❤️ using Next.js and Tailwind CSS
