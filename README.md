Here you go — clean, copy-paste ready:

---

# **WELVET — Zero-Inventory Creator Commerce Platform**

WELVET is a three-sided marketplace connecting **Retailers → Influencers → Customers**.
Retailers upload products, influencers curate “Looks,” and customers shop full outfits with a single checkout.
The system handles discovery, influencer attribution, commission tracking, and split-order fulfillment.

---

## 🚀 Tech Stack

| Layer      | Technology                       |
| ---------- | -------------------------------- |
| Frontend   | Next.js + TailwindCSS            |
| Backend    | Node.js / Next.js API Routes     |
| Database   | PostgreSQL                       |
| ORM        | Prisma                           |
| Auth       | Clerk / NextAuth with RBAC       |
| Storage    | Cloudinary / AWS S3              |
| Payments   | Razorpay / Stripe                |
| Deployment | Vercel + Railway/Render/Supabase |

---

## 🧠 Platform Roles

| Role           | Purpose                                   |
| -------------- | ----------------------------------------- |
| **Customer**   | Shops curated looks                       |
| **Influencer** | Creates looks and earns commission        |
| **Retailer**   | Uploads products and fulfills orders      |
| **Admin**      | Platform governance, payouts & moderation |

---

## 🗂 Database Structure (Overview)

Main models:

* `Users`
* `Products`
* `Looks`
* `LookItems`
* `Orders`
* `OrderItems`

These relationships enable product sourcing, look creation, and order splitting across multiple retailers.

---

## 🛍 User Flows

### 🧑‍💻 Customer Flow

1. Browse feed.
2. View Look.
3. Add single items or entire look to cart.
4. Master checkout.
5. Order fulfillment split by retailers.

### 🎨 Influencer Flow

1. Upload look image.
2. Tag products from catalog.
3. Publish to feed.
4. Track performance and commission.

### 🏪 Retailer Flow

1. Add products + inventory.
2. Receive sub-orders for only their items.
3. Ship and update order status.

---

## 💰 Revenue + Commission Logic

Example:

| Item Price | Platform | Influencer | Retailer |
| ---------- | -------- | ---------- | -------- |
| ₹1000      | ₹50      | ₹100       | ₹850     |

Tracked via wallet ledger for transparency and payouts.

---

## 📦 Local Setup

```sh
git clone <repo-url>
cd welvet
npm install
cp .env.example .env
npx prisma migrate dev
npm run dev
```

---

## 📁 Folder Structure

```
/app
  /dashboard
  /influencer
  /retailer
  /api
/prisma
/lib
/public
```

---

## 🛠 Development Roadmap

* Phase 1 — Auth + RBAC + DB Setup
* Phase 2 — Retailer Product System
* Phase 3 — Influencer Creation + Customer Feed
* Phase 4 — Cart + Payment + Split Orders + Wallet

---

## 🔮 Future Enhancements

* AI auto-product tagging from influencer images
* Adaptive recommendation engine
* Payout automation via Stripe Connect
* Social shopping features (followers, likes, saves)

---

## 📜 License

MIT License

---


