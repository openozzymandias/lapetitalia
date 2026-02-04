# Lapetitalia 🐾

> **Italian Luxury Pet Accessories Store for Chile**

La primera tienda online de accesorios de mascotas de lujo italianos en Chile.

## 🌟 Features

- 📦 **Catálogo de productos** con filtros por categoría y búsqueda
- 🛒 **Carrito de compras** completo
- 💳 **Checkout seguro** con Stripe y Mercado Pago
- 📋 **Panel de administración** para gestionar productos
- 🇮🇹 **Diseño italiano minimalista** de alta calidad
- 📱 **100% Responsive** - Mobile-first design
- 🔍 **SEO optimizado** para e-commerce
- 🗄️ **PostgreSQL** para datos confiables
- 🔐 **Autenticación** con Google OAuth

## 🚀 Tech Stack

- **Frontend:** Next.js 14 + React 18 + TypeScript
- **Styling:** Tailwind CSS
- **Backend:** Next.js API Routes
- **Database:** PostgreSQL + Prisma ORM
- **Authentication:** NextAuth.js v5
- **Payments:** Stripe + Mercado Pago
- **Deployment:** Vercel

## 📋 Setup

### Prerequisites
- Node.js 20+
- PostgreSQL 15+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/lapetitalia.git
cd lapetitalia

# Install dependencies
npm install

# Setup database
npx prisma migrate dev
npx prisma seed

# Setup environment variables
cp .env.example .env
# Edit .env with your values

# Run development server
npm run dev

# Open http://localhost:3000
```

## 🎨 Design

**Positioning:** "High-end Pet Luxury from Italy"

**Aesthetic:** Clean, minimalist Italian design with premium feel

**Color Palette:**
- Primary: Italian Blue (#0066CC)
- Accent: Gold (#C5A059)
- Neutral: White & Gray

## 📦 Product Categories

- **Perros** (Dogs): Collars, leashes, grooming tools
- **Gatos** (Cats): Scratching posts, toys, furniture
- **Pequeñas Mascotas**: Hamsters, rabbits
- **Exóticos**: Birds, reptiles

## 💳 Payment Methods

- **Stripe Chile** - Primary payment processor
- **Mercado Pago** - Local alternative for Chileans

## 🔐 Authentication

- Google OAuth (primary)
- Email/password (future)

## 📊 Database Schema

See [DATABASE.md](DATABASE.md) for complete schema.

**Main Tables:**
- `users` - User accounts
- `products` - Product catalog
- `orders` - Orders
- `order_items` - Order details

## 🚀 Deployment

### Vercel (Recommended)

```bash
npx vercel --prod
```

### Docker

```bash
docker build -t lapetitalia .
docker run -p 3000:3000 lapetitalia
```

## 📚 Documentation

- [API Documentation](API.md)
- [Database Schema](DATABASE.md)
- [Setup Guide](SETUP.md)
- [Environment Variables](ENV.md)
- [Contributing](CONTRIBUTING.md)

## 📝 License

MIT License - See LICENSE file for details

## 📧 Contact

**support@lapetitalia.cl**
**info@lapetitalia.cl**

## 🌐 Social

- Instagram: @lapetitalia
- TikTok: @lapetitalia

---

Made with ❤️ in Chile 🇨🇱
Made in Italy 🇮🇹
