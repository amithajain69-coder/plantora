# plantora
Plantora is a multi-vendor marketplace for discovering plants and gardening essentials. Buyers can shop listings from independent sellers, sellers can submit and manage listings, and administrators can review submissions and manage the marketplace.
# 🌱 Plantora – Bring Nature Home

**Plantora** is a multi-vendor online marketplace for discovering and purchasing plants and gardening essentials. The platform connects buyers with independent sellers and provides administrators with tools to manage sellers, product listings, orders, and marketplace activities.

The application supports three major roles: **Buyers, Sellers, and Administrators**, each with dedicated functionalities and access permissions.

---

## ✨ Key Features

### 🛍️ Buyer Features
- Browse and search plants and gardening products.
- Filter products by category, price range, and availability.
- Sort products based on available sorting options.
- View product images, variants, seller details, and plant care information where available.
- Add products to shopping cart and wishlist.
- Place orders and view order history.

### 🌿 Seller Features
- Apply for seller registration.
- Create and manage seller store profiles.
- Submit plant and gardening product listings for administrator approval.
- Upload multiple product images.
- Track product approval status and administrator feedback.
- Manage product details, inventory, and availability.
- View and manage customer orders.
- Update order fulfilment status.
- Access informational sales summaries.

**Note:** Seller payouts and payment processing are not currently provided by the application.

### 🛡️ Administrator Features
- Review, approve, reject, or suspend seller applications.
- Review submitted product listings.
- Approve or reject product submissions with feedback.
- Manage marketplace listings.
- Manage product categories, stock, variants, and images.
- Review registered users and customer orders.
- Manage order statuses.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, TypeScript, Vite, CSS, Lucide Icons |
| Backend | Python 3.14, FastAPI, SQLAlchemy, Pydantic, Uvicorn |
| Database | PostgreSQL 17 |
| Cache Service | Redis 7 |
| Containerization | Docker, Docker Compose |
| Web Server | Nginx |
| Frontend Runtime | Node.js 22 |

The frontend is built using React and TypeScript, while FastAPI handles backend APIs and PostgreSQL manages application data.

Docker Compose is used to run the application services together.

**Note:** Redis is included in the Docker Compose configuration but is not yet integrated into the backend application.

---

## 🏗️ System Architecture

```text
                 BUYER / SELLER / ADMIN
                           |
                           v
                    REACT FRONTEND
                     (TypeScript)
                           |
                           v
                     FASTAPI BACKEND
                           |
              +------------+------------+
              |            |            |
              v            v            v
          AUTHENTICATION MARKETPLACE   ADMIN
              |            |            |
              +------------+------------+
                           |
                           v
                      SQLALCHEMY
                           |
                           v
                       POSTGRESQL
                           |
                           v
                   PRODUCT & ORDER DATA

                 DOCKER COMPOSE
                        |
             +----------+----------+
             |          |          |
             v          v          v
          FRONTEND   BACKEND   DATABASE
           NGINX     FASTAPI   POSTGRESQL

                    REDIS SERVICE
                 (Provisioned, not
                  backend-integrated)
```

---

## 📂 Repository Structure

```text
Plantora/
│
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── admin_orders.py
│   │   ├── cart.py
│   │   ├── database.py
│   │   ├── main.py
│   │   ├── marketplace.py
│   │   ├── models.py
│   │   ├── orders.py
│   │   ├── schemas.py
│   │   └── security.py
│   │
│   ├── migrations/
│   ├── tests/
│   ├── Dockerfile
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── DirectPlantListing.tsx
│   │   ├── SellerAdminPanel.tsx
│   │   ├── SellerPortal.tsx
│   │   ├── sellerApi.ts
│   │   ├── App.css
│   │   └── index.css
│   │
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── package-lock.json
│
├── .env.example
├── docker-compose.yml
└── README.md
```

Generated files, local virtual environments, dependency directories, and local backups are excluded from the repository overview.

---

## 🚀 Getting Started

### Prerequisites

Make sure you have the following installed:

- Docker Engine with Docker Compose plugin, or Docker Desktop with Compose.
- Git.
- A code editor such as Visual Studio Code.

The following ports must be available:

| Service | Port |
|---|---|
| Frontend | 5173 |
| Backend API | 8000 |
| PostgreSQL | 5432 |
| Redis | 6379 |

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd Plantora
```

Replace `YOUR_REPOSITORY_URL` with your actual GitHub repository URL.

### 2. Configure Environment Variables

Create a local environment file:

**Linux / macOS:**

```bash
cp .env.example .env
```

**Windows PowerShell:**

```powershell
Copy-Item .env.example .env
```

Edit the `.env` file and configure the PostgreSQL credentials and a strong, locally generated `SECRET_KEY`.

Do not commit your `.env` file or use development credentials in production.

**Important:** If you already have an existing installation, preserve its current `.env` values, especially `POSTGRES_DB`, to maintain compatibility with the existing PostgreSQL data volume.

Docker Compose configures the backend to connect to PostgreSQL using `DB_HOST=db` and `DB_PORT=5432`.

### 3. Build and Start the Application

```bash
docker compose up --build -d
```

Check the running services:

```bash
docker compose ps
```

View backend logs:

```bash
docker compose logs -f backend
```

### 4. Stop the Application

```bash
docker compose down
```

This stops the containers while retaining named data volumes.

**Warning:** Avoid using `docker compose down -v` if you
