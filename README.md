<div align="center">

# 🎫 EVauceri — Tourist Voucher Platform

**A MERN web application that digitizes the process of issuing and redeeming state-funded tourist vouchers**, connecting three actors in a single platform: **guests**, **accommodation providers**, and **inspectors**.

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)](https://react.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=node.js)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb)](https://www.mongodb.com/)
[![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens)](https://jwt.io/)
[![License](https://img.shields.io/badge/License-ISC-blue.svg)](#-license)

</div>

---

## 📋 Table of Contents

- [About The Project](#-about-the-project)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Roles & Features](#-roles--features)
- [Core Workflow](#-core-workflow)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Project Structure](#-project-structure)
- [Glossary](#-glossary)
- [License](#-license)

---

## 📖 About The Project

**EVauceri** digitalizes the procedure of obtaining and using **tourist vouchers** — state subsidies that citizens can redeem for a subsidized stay at registered private accommodation.

The platform replaces a paper-based process with an end-to-end digital flow: a guest searches for accommodation and submits a reservation request (with or without a voucher), the accommodation provider approves or rejects it, records the guest's stay in the legally required registry, and — when a voucher is used — the system issues a digital voucher with a **QR code** that encodes all of its details.

> ℹ️ The user interface is written in **Serbian**, so domain terms in the code and database keep their original names. See the [Glossary](#-glossary) for a translation of the key terms.

---

## 🛠 Tech Stack

### **Frontend**
* **React 18** – component-based SPA (bootstrapped with Create React App)
* **React Router v6** – client-side routing and nested role dashboards
* **react-datepicker** / **react-select** / **react-modal** – reservation dates, dropdowns and modal dialogs
* **qrcode.react** – rendering the voucher QR code
* **react-icons**, **date-fns** – icons and date formatting

### **Backend**
* **Node.js + Express** – RESTful API
* **Mongoose (MongoDB)** – data modeling and access
* **jsonwebtoken (JWT)** – stateless authentication
* **bcrypt** – password hashing
* **mongoose-sequence** – auto-incrementing voucher / registry numbers (`JBV`, `JBE`)
* **qrcode** – generating the voucher QR payload
* **validator** – input validation

### **Database**
* **MongoDB** – hosted on MongoDB Atlas or run locally

---

## 🏗 Architecture

A classic **3-tier** structure, split into a React client and an Express server:

```text
┌──────────────────────────────┐
│           CLIENT             │   React 18 SPA (port 3000)
│  pages · components · hooks  │   Auth / Gost / Stanodavac / Inspektor contexts
└───────────────┬──────────────┘
                │  HTTP (JSON) · dev proxy → localhost:4000
                ▼
┌──────────────────────────────┐
│           SERVER             │   Express API (port 4000)
│   routes ──► controllers     │   JWT-protected endpoints under /api
│                 │            │
│                 ▼            │
│             models           │   Mongoose schemas + business static methods
└───────────────┬──────────────┘
                │  Mongoose ODM
                ▼
┌──────────────────────────────┐
│          MONGODB             │   Gost · Stanodavac · Inspektor · Smestaj ·
│  collections (documents)     │   SmestajnaJedinica · Zahtev · Vaucer ·
└──────────────────────────────┘   Evidencija · Ocena · Naselje · BrojVaucera
```

**Request flow:** `Route → Controller → Model (Mongoose)`. Routes only map paths to controller functions, controllers hold the request logic, and models define the schema along with static helpers such as `register()` and `login()`.

---

## 👥 Roles & Features

### 🧳 Gost (Guest)
* Registration and login (password stored as a bcrypt hash, auth via JWT).
* Browse and **search** accommodations (`Smestaj`) and accommodation units (`SmestajnaJedinica`).
* View the best-rated accommodations and rate a stay (`Ocena`).
* Submit a **reservation request** (`Zahtev`) — optionally paid with a **voucher** or directly.
* View the issued voucher together with its **QR code**.
* Card-based payment details for reservations.

### 🏠 Stanodavac (Accommodation Provider)
* Registration and login.
* Add and manage accommodation facilities and their units (amenities, price, photos).
* Review incoming reservation requests and **approve / reject** them.
* Issue vouchers for approved stays and view issued vouchers.
* Keep the **guest registry** (`Evidencija`) — check guests in and out.

### 🔍 Inspektor (Inspector)
* Registration and login.
* Review accommodation providers and their facilities.
* Record **penalties** (`Kazne`) for irregularities.

---

## 🔄 Core Workflow

The voucher lifecycle, from request to check-out:

```text
 Gost                     Stanodavac                  Sistem
  │                            │                         │
  │ 1. submit reservation      │                         │
  │    (Zahtev, with/without   │                         │
  │     voucher)  ─────────────►                         │
  │                            │ 2. approve / reject     │
  │                            │    the request          │
  │                            │                         │
  │                            │ 3. check guest in  ────►│ Evidencija created
  │                            │    (registruje gosta)   │ (+ Vaucer issued, if
  │                            │                         │  voucher-based) → JBV
  │                            │                         │  + QR code
  │ 4. receives voucher + QR ◄─┼─────────────────────────│
  │                            │                         │
  │                            │ 5. check guest out ────►│ Evidencija status
  │                            │                         │ → "Odjavljen"
```

1. The guest submits a **reservation request** (`Zahtev`) for a chosen unit, optionally using a voucher.
2. The provider **approves or rejects** it.
3. On approval the guest is recorded in the **guest registry** (`Evidencija`); for voucher-based stays the system issues a **voucher** (`Vaucer`) with an auto-incremented `JBV` and a **QR code** carrying all details.
4. The guest can view the voucher and its QR code.
5. On departure the provider closes the registry entry (status `"Odjavljen"`).

---

## 🚀 Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/) 16.20.1 or higher (LTS recommended) and npm
* A [MongoDB](https://www.mongodb.com/) database — either a **MongoDB Atlas** cluster or a local instance

### 1. Backend (server)

```bash
cd Aplikacija/server
npm install

# create the environment file (see Environment Variables below)
# then start the API
npm run dev      # nodemon, auto-reload
# or
npm start
```

The API listens on `http://localhost:4000`.

### 2. Frontend (client)

```bash
cd Aplikacija/client
npm install
npm start
```

The SPA runs on `http://localhost:3000` and proxies API requests to the backend via the CRA `proxy` setting.

---

## 🔑 Environment Variables

The backend reads its configuration from `Aplikacija/server/.env` (git-ignored). Copy the template and fill in your own values:

```bash
cd Aplikacija/server
cp .env.example .env
```

```env
PORT=4000
MONG_URI=mongodb+srv://<user>:<password>@<cluster>/<db>
SECRET=<your-jwt-signing-secret>
```

| Variable   | Description                                              |
|------------|----------------------------------------------------------|
| `PORT`     | Port the Express server listens on (e.g. `4000`)         |
| `MONG_URI` | MongoDB connection string (Atlas or local)              |
| `SECRET`   | Secret key used to sign and verify JWT tokens            |

> ⚠️ Never commit real credentials. Use your own `MONG_URI` and a strong random `SECRET`.

---

## 📁 Project Structure

```text
EVauceri/
├─ Aplikacija/
│  ├─ client/                  # React SPA
│  │  └─ src/
│  │     ├─ komponente/        # reusable UI components
│  │     ├─ stranice/          # page-level screens
│  │     ├─ kontekst/          # React contexts (Auth, Gost, Stanodavac, …)
│  │     ├─ hooks/             # custom hooks (useLogin, useRegister, …)
│  │     └─ App.js             # routes
│  └─ server/                  # Express API
│     ├─ routes/               # endpoint definitions (per resource)
│     ├─ controllers/          # request handlers
│     ├─ models/               # Mongoose schemas
│     ├─ middleware/           # JWT auth middleware
│     └─ server.js             # app entry point
└─ Dokumentacija/              # project documentation (vision, spec, tests, guide)
```

---

## 📚 Glossary

The following Serbian domain terms appear throughout the code and database:

| Term (SR)              | English                              |
|------------------------|--------------------------------------|
| Gost                   | Guest                                |
| Stanodavac             | Accommodation provider / host        |
| Inspektor              | Inspector                            |
| Smestaj                | Accommodation (facility)             |
| Smestajna jedinica     | Accommodation unit (room)            |
| Vaucer                 | Voucher                              |
| Zahtev                 | Reservation request                  |
| Evidencija             | Guest registry (check-in/out log)    |
| Ocena                  | Rating / review                      |
| Naselje                | Settlement / locality                |
| Placanje               | Payment                              |
| Kazne                  | Penalties                            |

---

## 📜 License

Distributed under the **ISC** License.
