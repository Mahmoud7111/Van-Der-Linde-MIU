<div align="center">

<a href="https://van-der-linde1.vercel.app"><img src="docs/readme/hero.svg" alt="Van Der Linde: Browse it. Build it. Wear it in AR. An animated gold watch ticks on a navy background." width="100%"></a>

<br>

[![Visit the boutique](https://img.shields.io/badge/VISIT_THE_BOUTIQUE-c9a84c?style=for-the-badge)](https://van-der-linde1.vercel.app)
[![Open the 3D configurator](https://img.shields.io/badge/BUILD_A_WATCH_IN_3D-0d1b2a?style=for-the-badge)](https://van-der-linde1.vercel.app/configurator)

![React 19](https://img.shields.io/badge/React_19-0d1b2a?style=flat-square&logo=react&logoColor=c9a84c)
![Vite 8](https://img.shields.io/badge/Vite_8-0d1b2a?style=flat-square&logo=vite&logoColor=c9a84c)
![Node.js](https://img.shields.io/badge/Node.js-0d1b2a?style=flat-square&logo=nodedotjs&logoColor=c9a84c)
![Express 5](https://img.shields.io/badge/Express_5-0d1b2a?style=flat-square&logo=express&logoColor=c9a84c)
![MongoDB](https://img.shields.io/badge/MongoDB-0d1b2a?style=flat-square&logo=mongodb&logoColor=c9a84c)
![Vercel](https://img.shields.io/badge/Vercel-0d1b2a?style=flat-square&logo=vercel&logoColor=c9a84c)

[Configurator](#the-configurator) · [Tour](#a-walk-through-the-boutique) · [Features](#whats-inside) · [Architecture](#under-the-caseback) · [Run it](#wind-it-up) · [API](#api-reference) · [Team](#the-watchmakers)

</div>

<br>

**Van Der Linde** is a complete online boutique for luxury watches. Customers can explore the catalogue, design their own watch in 3D, place it in their room with augmented reality, and check out in English or Arabic. Behind the counter, a protected dashboard runs products, orders, users and reviews.

<img src="docs/readme/stats.svg" alt="5,184 watch builds, 4 3D models, 5 currencies, 544 interface strings in English and Arabic, 46 API endpoints" width="100%">

<br>

## The configurator

<a href="https://van-der-linde1.vercel.app/configurator"><img src="docs/readme/configurator.jpg" alt="3D configurator showing a watch with a yellow gold case, green ceramic bezel and emerald dial, with an itemised total of $7,200" width="100%"></a>

Choose one of four 3D models, then a case, bezel, dial and strap. Colour, metalness and roughness change on the model as you click, and the price updates with every choice.

**Then try it in your room.** On a phone, the watch opens in the device's own AR viewer. On a desktop, a QR code hands it over to your phone. When the design is right, send it in: the request is saved, the boutique is notified, and you get a confirmation by email.

<img src="docs/readme/divider.svg" alt="" width="100%">

## A walk through the boutique

<table>
  <tr>
    <td width="50%"><img src="docs/readme/home.jpg" alt="Home page with the headline The Art of Watchmaking over a cinematic desert video"><br><b>The entrance.</b> Cinematic video and a cursor shaped like a clock hand.</td>
    <td width="50%"><img src="docs/readme/shop.jpg" alt="Shop page with a filter panel and a grid of watches"><br><b>The collection.</b> Filter by brand, collection, gender, rating and price.</td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/product.jpg" alt="Product page for the Panthère de Cartier in dark mode"><br><b>The timepiece.</b> Details, availability and customer reviews.</td>
    <td width="50%"><img src="docs/readme/arabic.jpg" alt="The same product page in Arabic, mirrored right to left, in light mode"><br><b>The same page, mirrored.</b> Arabic, right to left, in light mode.</td>
  </tr>
</table>

<img src="docs/readme/divider.svg" alt="" width="100%">

## What's inside

| For customers | Behind the counter |
| :--- | :--- |
| **Watch quiz** that matches gender, style and brand to the catalogue | **Dashboard** with revenue, order status, users and recent orders |
| **Gifting** with wrapping, a card and a personal message | **Product management** to add, edit and remove watches |
| **Three-step checkout** with card or cash on delivery | **Order tracking** from pending to delivered |
| **Reviews** with a verified badge after delivery | **Review moderation** that recalculates ratings on delete |
| **Shopping assistant** that searches by brand, style and budget | **User management** behind role-based access |
| **Five currencies** at live exchange rates: USD, EUR, EGP, SAR, AED | **Email notifications** for custom watch requests |

> [!NOTE]
> Card payments are a demonstration. Card numbers are checked for validity, but no money is charged and only the last four digits are stored.

<img src="docs/readme/divider.svg" alt="" width="100%">

## Under the caseback

```mermaid
flowchart LR
    U([Customer]) --> SPA

    subgraph Frontend["Frontend"]
        SPA["React 19 + Vite<br/>34 lazy-loaded pages"]
        CTX["Six contexts<br/>theme · language · currency<br/>auth · cart · wishlist"]
        AR["model-viewer<br/>3D and AR"]
        SPA --- CTX
        SPA --- AR
    end

    subgraph Backend["REST API · Express 5"]
        MW["Middleware on /api<br/>Helmet · CORS · JWT · rate limits"]
        CT["Controllers"]
        SV["Services"]
        MW --> CT --> SV
    end

    SPA --> MW
    SV --> DB[("MongoDB")]
    SV --> SMTP["SMTP email"]
    SPA -.-> FX["Live exchange rates"]

    classDef gold fill:#0d1b2a,stroke:#c9a84c,color:#f8f0e5
    class U,SPA,CTX,AR,MW,CT,SV,DB,SMTP,FX gold
    style Frontend fill:transparent,stroke:#c9a84c
    style Backend fill:transparent,stroke:#c9a84c
```

**Security details**

- Sessions use a JWT in an `httpOnly` cookie, which page scripts cannot read.
- Passwords are hashed with bcrypt at 12 rounds and left out of query results by default.
- Password reset links work once, expire after an hour, and are stored only as SHA-256 hashes.
- Login, registration, chat and configurator requests are rate limited.

<details>
<summary><b>Project structure</b></summary>

```text
Van-Der-Linde-MIU/
├── app.js              Express entry point
├── config/             Database, environment and CORS
├── routes/             Endpoint definitions
├── controllers/        Request and response handling
├── services/           Business logic
├── models/             Mongoose schemas
├── middleware/         Auth, uploads, rate limits, errors
├── utils/              JWT, cookies, email, validation
└── views/              React frontend
    └── src/
        ├── pages/      One folder per area of the site
        ├── components/ Reusable interface pieces
        ├── context/    Global state
        ├── services/   API calls
        ├── hooks/      Shared React hooks
        ├── data/       Translations and testimonials
        └── styles/     Design tokens and animations
```

</details>

<img src="docs/readme/divider.svg" alt="" width="100%">

## Wind it up

You need **Node.js 20.19+ or 22.12+** and a **MongoDB** database, local or on Atlas.

**1. Get the code**

```bash
git clone https://github.com/Mahmoud7111/Van-Der-Linde-MIU.git
cd Van-Der-Linde-MIU
npm install
npm install --prefix views
```

The 3D models, photos and video make this a large download.

**2. Add your settings**

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder text:

| Variable | What to enter |
| :--- | :--- |
| `MONGODB_URI` | Your MongoDB connection string |
| `JWT_SECRET` | A long, random string |
| `FRONTEND_URL` | `http://localhost:5173` for local work |
| `EMAIL_HOST`, `EMAIL_PORT` | Your SMTP server, for example `smtp.gmail.com` and `587` |
| `EMAIL_USER`, `EMAIL_PASS` | Your SMTP login. Gmail needs an app password |
| `EMAIL_FROM` | The sender customers will see |
| `ADMIN_EMAIL` | Where custom watch requests are sent |

`PORT`, `NODE_ENV` and `JWT_EXPIRE` already have working values. The email settings are needed for password resets and configurator requests.

**3. Start both servers**, each in its own terminal

```bash
npm run dev                  # API on http://localhost:5000
```

```bash
npm run dev --prefix views   # Boutique on http://localhost:5173
```

> [!TIP]
> A new database starts empty. Add brands and collections directly in MongoDB, register an account, and change its `role` to `admin`. You can then add watches from `/admin/watches`.

<details>
<summary><b>Deploying to Vercel</b></summary>

<br>

The repository deploys as two Vercel projects:

1. **API:** use the repository root and add the variables from `.env`. Set `FRONTEND_URL` to your frontend's address.
2. **Frontend:** use `views/` as the root directory. In `views/vercel.json`, point the `/api` rewrite at your API project.

The rewrite keeps browser requests on one domain, so the login cookie also works in Safari.

</details>

<img src="docs/readme/divider.svg" alt="" width="100%">

## API reference

Every endpoint returns `{ success, message, data }`. Check that the server is up with `GET /api/health`.

**Access:** 🌐 public · 🔑 signed in · 👑 admin

<details>
<summary><b>Accounts</b></summary>

| Method | Endpoint | Access | Purpose |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/auth/register` | 🌐 | Create an account |
| `POST` | `/api/auth/login` | 🌐 | Sign in |
| `POST` | `/api/auth/logout` | 🌐 | Sign out |
| `GET` | `/api/auth/me` | 🔑 | Get the current user |
| `POST` | `/api/auth/forgot-password` | 🌐 | Email a reset link |
| `POST` | `/api/auth/reset-password` | 🌐 | Set a new password |
| `GET` `PUT` | `/api/users/profile` | 🔑 | View or update your profile |
| `POST` | `/api/users/profile/picture` | 🔑 | Upload a profile picture |
| `GET` | `/api/users` | 👑 | List users |
| `DELETE` | `/api/users/:id` | 👑 | Delete a user |

</details>

<details>
<summary><b>Catalogue and reviews</b></summary>

| Method | Endpoint | Access | Purpose |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/watches` | 🌐 | List watches |
| `GET` | `/api/watches/:id` | 🌐 | Get one watch |
| `POST` | `/api/watches` | 👑 | Add a watch |
| `PUT` `DELETE` | `/api/watches/:id` | 👑 | Update or delete a watch |
| `GET` | `/api/brands` | 🌐 | List brands |
| `GET` | `/api/collections` | 🌐 | List collections |
| `GET` | `/api/collections/:slug` | 🌐 | Get one collection |
| `GET` | `/api/watches/:watchId/reviews` | 🌐 | List a watch's reviews |
| `POST` | `/api/watches/:watchId/reviews` | 🔑 | Write a review |
| `DELETE` | `/api/watches/:watchId/reviews/:id` | 👑 | Delete a watch's review |
| `GET` | `/api/reviews` | 👑 | List all reviews |
| `DELETE` | `/api/reviews/:id` | 👑 | Delete any review |

`GET /api/watches` accepts `category`, `collection`, `brand`, `gender`, `search`, `rating`, `minPrice`, `maxPrice` and `sort` (`price-asc`, `price-desc` or `rating`). For example:

```text
/api/watches?brand=Rolex&maxPrice=20000&sort=price-asc
```

</details>

<details>
<summary><b>Cart, wishlist and orders</b></summary>

| Method | Endpoint | Access | Purpose |
| :--- | :--- | :---: | :--- |
| `GET` `DELETE` | `/api/cart` | 🔑 | View or empty the cart |
| `POST` | `/api/cart/items` | 🔑 | Add a watch |
| `PUT` `DELETE` | `/api/cart/items/:watchId` | 🔑 | Change quantity or remove |
| `GET` `POST` | `/api/wishlist` | 🔑 | View or add to the wishlist |
| `DELETE` | `/api/wishlist/:watchId` | 🔑 | Remove from the wishlist |
| `POST` | `/api/orders` | 🔑 | Place an order |
| `GET` | `/api/orders/mine` | 🔑 | List your orders |
| `GET` | `/api/orders/:id` | 🔑 | Get one of your orders |
| `GET` | `/api/orders/validate-bin/:bin` | 🌐 | Look up a card's issuer |
| `GET` | `/api/orders` | 👑 | List all orders |
| `PUT` | `/api/orders/:id/status` | 👑 | Update order status |
| `PUT` | `/api/orders/:id/pay` | 👑 | Mark an order as paid |
| `GET` | `/api/shipping/rates` | 🌐 | List shipping rates |
| `GET` | `/api/shipping/rates/:id` | 🌐 | Get one shipping rate |

</details>

<details>
<summary><b>Configurator, assistant and dashboard</b></summary>

| Method | Endpoint | Access | Purpose |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/configurator/submit` | 🌐 | Send a custom watch request |
| `GET` | `/api/configurator/requests` | 👑 | List custom watch requests |
| `POST` | `/api/chatbot/message` | 🌐 | Ask the shopping assistant |
| `GET` | `/api/admin/stats` | 👑 | Get dashboard figures |

</details>

For a deeper look, read the [full project flow](FULL_PROJECT_FLOW.md) and the [frontend developer guide](views/VanDerLinde-DevGuide.md).

<img src="docs/readme/divider.svg" alt="" width="100%">

## The watchmakers

<div align="center">

**Mahmoud Sayed** · **Mina Samaan Zakaria** · **Ahmed Emad** · **Omar Mohamed Abass** · **Omar Magdy**

A university web development project, MIU

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="views/public/Logo2Dark.png">
  <img src="views/public/Logo2.png" alt="Van Der Linde, Geneva, Est. 1887" width="300">
</picture>

<br><br>

<sub>Van Der Linde is a fictional boutique made for learning. Watch names, logos and images belong to their respective owners.</sub>

</div>
