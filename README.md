# Mamlicha Lach Begadol 🩷
### A Community Platform for Women with a Full Bust (D–L cups)

> A full-stack web application where women share clothing recommendations for a full bust (D–L cups), discuss fit and style in a community forum, and find advice based on their measurements.

---

## 🌐 Live Features

- **Recommendations Search & Filters**: Browse recommendations filtered by chest circumference (60–150), cup size (D–L), category, and features, plus free-text search over description and store
- **Submit a Recommendation**: Add product details and a photo, with a manual brush tool to blur parts of the image before upload
- **Community Forum**: Post questions and replies with optional anonymity, with real-time search and pagination
- **Image Uploads**: Photos are uploaded to cloud storage (Cloudinary) for both recommendations and forum posts
- **Admin Dashboard**: Password-protected panel to edit and delete recommendations and forum posts
- **Email Notifications**: Admin email for every new recommendation and forum post, with a one-click delete link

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
| **Frontend** | Vanilla HTML / CSS / JavaScript (HTML5 Canvas for image blur) |

---

## 📁 Project Structure

```
mamlicha-app-/
├── client/
│   ├── index.html          # Home: browse and filter recommendations
│   ├── recommend.html      # Submit a new recommendation (with image blur)
│   ├── forum.html          # Community forum
│   ├── admin.html          # Admin panel (password-protected)
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── search.js       # Home page filters and results
│       ├── recommend.js    # Submit form and image blur tool
│       └── forum.js        # Forum posts, replies, and search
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
| `GET` | `/api/recommendations` | Fetch recommendations (supports filters, max 50 results) |
| `POST` | `/api/recommendations` | Submit a new recommendation |

**Query filters:** `circumference`, `cup`, `category`, `features`, `q` (free-text search)

### Forum &nbsp;`/api/forum`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/forum` | Fetch posts (max 100, newest first) |
| `POST` | `/api/forum` | Create a new post |
| `POST` | `/api/forum/:id/reply` | Reply to a post |

### Upload &nbsp;`/api/upload`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/upload` | Upload a base64 image to Cloudinary |

### Admin &nbsp;`/api/admin`

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/admin/login` | Admin login check |
| `GET` | `/api/admin/data/recommendations` | All recommendations (admin password required) |
| `GET` | `/api/admin/data/forum` | All forum posts (admin password required) |
| `PUT` | `/api/admin/data/recommendation/:id` | Edit a recommendation (admin password required) |
| `PUT` | `/api/admin/data/forum/:id` | Edit a forum post (admin password required) |
| `DELETE` | `/api/admin/data/recommendation/:id` | Delete a recommendation (admin password required) |
| `DELETE` | `/api/admin/data/forum/:id` | Delete a forum post (admin password required) |
| `GET` | `/api/admin/delete/recommendation/:id?token=` | Token-based deletion via email link |
| `GET` | `/api/admin/delete/forum/:id?token=` | Token-based deletion via email link |

---

## ⚙️ Setup & Installation

```bash
git clone https://github.com/Mika315/mamlicha-app-.git
cd mamlicha-app-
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
| **Email privacy** | Submitter emails are hashed with bcrypt before storage and are never returned by the API |
| **Secure deletion** | Each recommendation and post receives a `crypto.randomBytes(32)` delete token, sent only to the admin via email |
| **Admin protection** | Admin data routes require an `x-admin-password` header validated server-side |
| **Image privacy** | Users can blur parts of a photo with a brush tool before upload. This is manual, not automatic face detection |
| **Payload limits** | JSON and URL-encoded bodies capped at 20MB to prevent abuse |

---

## 📊 Data Models

### Recommendation
```
circumference (60–150) | cup (D–L) | category
store | link | features[] | description | imageUrl
isAnonymous | email (hashed)
deleteToken | createdAt
```

### ForumPost
```
title | body | displayName | isAnonymous
email (hashed) | imageUrl | replies[] | deleteToken | createdAt
```

---

*Built with JavaScript (Node.js / Express), no frontend framework*
