[README.md](https://github.com/user-attachments/files/28954632/README.md)
# Mamlicha Lach Bagadol 🩷
### A Community Platform for Plus-Size Women

> A full-stack web application that empowers plus-size women to share clothing recommendations, engage in community discussions, and find fashion advice tailored to their measurements.

---

## 🌐 Live Features

- **Smart Recommendation Engine** — Filter clothing recommendations by chest circumference, cup size, category, and features
- **Community Forum** — Post questions and replies with optional anonymity
- **Image Uploads** — Attach photos to recommendations and forum posts via cloud storage
- **Admin Dashboard** — Password-protected panel for content moderation with one-click email deletion links
- **Email Notifications** — Automated admin alerts for every new submission

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Runtime** | Node.js |
| **Server** | Express.js |
| **Database** | MongoDB Atlas (cloud) |
| **ODM** | Mongoose |
| **Image Storage** | Cloudinary |
| **Email Service** | SendGrid |
| **Security** | bcryptjs (email hashing), crypto (secure delete tokens) |
| **Config** | dotenv |
| **Dev Tool** | nodemon |
| **Frontend** | Vanilla HTML / CSS / JavaScript |

---

## 📁 Project Structure

```
mamlicha/
├── client/
│   ├── index.html          # Home — browse recommendations
│   ├── recommend.html      # Submit a new recommendation
│   ├── forum.html          # Community forum
│   └── admin.html          # Admin panel (password-protected)
│
└── server/
    ├── index.js            # Express app entry point
    ├── models/
    │   ├── Recommendation.js
    │   └── ForumPost.js
    ├── routes/
    │   ├── recommendations.js
    │   ├── forum.js
    │   ├── upload.js
    │   └── admin.js
    └── services/
        ├── cloudinary.js   # Image upload service
        └── email.js        # SendGrid email service
```

---

## 🔌 API Reference

### Recommendations &nbsp;`/api/recommendations`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/recommendations` | Fetch recommendations (supports filters) |
| `POST` | `/api/recommendations` | Submit a new recommendation |

**Query filters:** `circumference`, `cup`, `category`, `features`, `q` (free-text search)

### Forum &nbsp;`/api/forum`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/forum` | Fetch all posts |
| `POST` | `/api/forum` | Create a new post |
| `POST` | `/api/forum/:id/reply` | Reply to a post |

### Upload &nbsp;`/api/upload`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/upload` | Upload a base64 image to Cloudinary |

### Admin &nbsp;`/api/admin`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/admin/login` | Admin authentication |
| `GET` | `/api/admin/data/recommendations` | All recommendations |
| `GET` | `/api/admin/data/forum` | All forum posts |
| `PUT` | `/api/admin/data/recommendation/:id` | Edit a recommendation |
| `PUT` | `/api/admin/data/forum/:id` | Edit a forum post |
| `DELETE` | `/api/admin/data/recommendation/:id` | Delete a recommendation |
| `DELETE` | `/api/admin/data/forum/:id` | Delete a forum post |
| `GET` | `/api/admin/delete/recommendation/:id?token=` | Token-based deletion via email link |
| `GET` | `/api/admin/delete/forum/:id?token=` | Token-based deletion via email link |

---

## ⚙️ Setup & Installation

```bash
git clone https://github.com/your-username/mamlicha.git
cd mamlicha
npm install
```

Create a `.env` file in the root directory:

```env
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/mamlicha
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
SENDGRID_API_KEY=your_sendgrid_key
SENDGRID_FROM_EMAIL=contact.mamlicha@gmail.com
ADMIN_PASSWORD=your_admin_password
BASE_URL=http://localhost:3000
PORT=3000
```

**Run in development:**
```bash
npm run dev
```

**Run in production:**
```bash
npm start
```

---

## 🔒 Security Design

| Feature | Implementation |
|---------|---------------|
| **Email privacy** | User emails are hashed with bcrypt before storage — never stored in plain text |
| **Secure deletion** | Each post/recommendation receives a `crypto.randomBytes(32)` delete token, sent only to the admin via email |
| **Admin protection** | All admin routes require an `x-admin-password` header validated server-side |
| **Payload limits** | JSON and URL-encoded bodies capped at 20MB to prevent abuse |

---

## 📊 Data Models

### Recommendation
```
circumference (Number) | cup (String) | category (String)
store | link | features[] | description | imageUrl
isAnonymous | email (hashed) | embedding[] | deleteToken | createdAt
```

### ForumPost
```
title | body | displayName | isAnonymous
email (hashed) | imageUrl | replies[] | deleteToken | createdAt
```

---

*Built with JavaScript (Node.js / Express) — no frontend framework*
