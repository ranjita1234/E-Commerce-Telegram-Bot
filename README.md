# 🛒 E-Commerce Telegram Bot

An interactive food ordering application integrated with Telegram that allows users to browse food items, manage their shopping cart, enter delivery details, and proceed through checkout — all through a Telegram Mini App.

## 📌 Project Overview

The E-Commerce Telegram Bot provides a convenient food ordering experience by combining Telegram Bot functionality with a React-based web application. The backend is developed using Node.js and Express.js, while MongoDB is used for storing product information.

Users can access the shopping interface directly from Telegram using the bot's **Shop Now** button.

## ✨ Key Features

- **Telegram Bot Integration:** Start shopping directly through Telegram.
- **Food Categories:** Browse different food categories and available items.
- **Product Listing:** View food items with images and prices.
- **Shopping Cart:** Add or remove products and manage item quantities.
- **Checkout:** Review selected items and calculate the order total.
- **Delivery Details:** Enter customer and delivery address information.
- **Payment Selection:** Choose UPI or Debit/Credit Card as a payment method.
- **MongoDB Integration:** Store and retrieve product information.
- **Admin/Product Management APIs:** Add, read, and delete product lists through backend routes.
- **Responsive Interface:** User-friendly React-based shopping interface.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | Database |
| Mongoose | Database connectivity and schema management |
| Telegraf.js | Telegram Bot integration |
| Vite | Frontend development and build tool |
| CSS | UI styling |
| dotenv | Environment configuration |

## 🏗️ Project Architecture

```text
E-Commerce Telegram Bot
│
├── Telegram Bot (Telegraf.js)
│       │
│       └── Shop Now Button
│               │
│               ▼
├── React Telegram Mini App
│       │
│       ├── Food Categories
│       ├── Product Listing
│       ├── Shopping Cart
│       ├── Checkout
│       ├── Delivery Address
│       └── Payment Selection
│
├── Node.js + Express Backend
│       │
│       ├── Product Controllers
│       ├── API Routes
│       └── Database Server
│
└── MongoDB Database
        │
        └── Product Information
```

## 📂 Project Structure

```text
ecomTelBot/
│
├── public/
├── src/
│   ├── assets/
│   │   ├── img/
│   │   └── style/
│   │
│   ├── components/
│   ├── controller/
│   ├── db/
│   │   └── models/
│   ├── pages/
│   ├── router/
│   ├── script/
│   │   └── bot.cjs
│   ├── steps/
│   │
│   ├── App.jsx
│   └── main.jsx
│
├── main.cjs
├── package.json
├── vite.config.js
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/ecomTelBot.git
```

### 2. Navigate to the Project Directory

```bash
cd ecomTelBot
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory.

```env
BOT_TOKEN=your_telegram_bot_token
WEB_LINK=your_deployed_frontend_url
BOT_PORT=3000
MONGO_URL=your_mongodb_connection_string
RENDER_EXTERNAL_URL=your_public_backend_url
```

**Environment Variable Description:**

- `BOT_TOKEN`: Telegram bot token obtained from BotFather.
- `WEB_LINK`: Public URL of the React Mini App.
- `BOT_PORT`: Backend server port.
- `MONGO_URL`: MongoDB connection string.
- `RENDER_EXTERNAL_URL`: Public HTTPS backend URL used for Telegram webhook configuration.

### 5. Run the Application

Start the frontend development server:

```bash
npm run dev
```

Start the backend and Telegram bot server in a separate terminal:

```bash
npm start
```

The backend runs on port `3000` by default.

### 6. Build for Production

```bash
npm run build
```

## 🤖 Telegram Bot Setup

1. Open Telegram and search for **@BotFather**.
2. Create a new bot using `/newbot`.
3. Copy the generated bot token.
4. Add the token to the `.env` file as `BOT_TOKEN`.
5. Configure the frontend URL and public backend URL.
6. Deploy the application and backend to publicly accessible HTTPS URLs.
7. Open your bot and send `/start`.
8. Click the **Shop Now** button to access the Mini App.

## 🔗 Backend API Routes

The backend exposes the following route groups:

| Endpoint | Purpose |
|---|---|
| `/` | Check whether the backend server is running |
| `/server/` | Check backend database server status |
| `/server/health` | Database health endpoint |
| `/server/list` | Product list management |
| `/server/read` | Read product information |
| `/server/del` | Delete product information |
| `/bot` | Telegram webhook endpoint |

## 🚀 Future Enhancements

- Integrate secure payment gateway APIs.
- Implement order placement and order history.
- Add order tracking and delivery status.
- Develop a dedicated admin dashboard.
- Implement customer authentication.
- Add product search and filtering.
- Improve payment processing and transaction verification.

## 🎯 Project Objective

To simplify online food ordering by integrating Telegram Bot technology with a web-based shopping interface, providing users with a convenient and interactive ordering experience.

## 👩‍💻 Developed With

**Technologies:** React.js | Node.js | Express.js | MongoDB | Telegraf.js

**Project:** E-Commerce Telegram Bot
