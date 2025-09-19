# Book Explorer  

A full-featured book review, scraping, and management application built with the MERN stack (`MongoDB`, `Express`, `React`, `Node.js`). Users can browse books, leave reviews with star ratings, and manage their favorites. Admins have extended capabilities for adding, editing, and deleting books, as well as managing user data and access.  

**Live Link:** _[Add your deployed URL here if available]_  

---

## Features  

### 🔐 User Authentication  
- Secure user registration and login system.  
- JWT for authorization.  
- Bcrypt for password hashing.  

### 📚 Book Listing with Reviews & Ratings  
- Browse and search for books.  
- Leave comprehensive reviews with star ratings.  
- Read and gain insights from community reviews.  

### 👤 User Profile Pages  
- Personalized profiles to track activity.  
- Manage and curate a list of favorite books.  

### 🛡️ User Roles & Permissions  
- Differentiation between user and admin roles.  
- Admin capabilities to add, update, and delete book listings.  
- Manage user data and user roles (excluding a master admin).  

---

## Data Source (Scraping Integrated into Backend)  

We use the public demo site **[Books to Scrape](https://books.toscrape.com/)** for testing scraping capabilities.  
(This site is designed for scraping practice and is safe to use.)  

Scraped book details:  
- Title  
- Price  
- Stock Availability  
- Rating  
- Book Detail Page URL  
- Thumbnail Image URL  

**Scraping runs inside the backend (Node.js)** – a script/service is included in the backend to fetch and refresh data in MongoDB.  

---

## Functional Requirements  

### 1️⃣ Scraper Service (inside backend)  
- A function in the backend fetches data from Books to Scrape.  
- Can be triggered via API (bonus: schedule with cron).  

### 2️⃣ Backend (API Service)  
- **GET /api/books** → Paginated list of books with filters & search.  
- **GET /api/books/:id** → Detailed information for a single book.  
- (Bonus) **POST /api/refresh** → Triggers fresh scraping of the data source and updates the database.  

### 3️⃣ Frontend (React Application)  
- Home Page: Paginated list of books with Title, Price, Thumbnail, Rating, Availability.  
- Search & Filter: Search by title, filter by rating, stock status, price range.  
- Details Page/Modal: Clicking a book shows detailed info.  
- Responsive UI using Tailwind CSS and Shadcn components.  

---

## Technologies Used  

### Frontend  
- React.js  
- Recoil for State Management  
- Tailwind CSS  
- Shadcn UI library  
- React Hook Form  
- Tanstack Tables  
- Lucide-React for icons  

### Backend  
- Node.js  
- Express.js  
- MongoDB + Mongoose  
- Multer  
- CORS  
- JWT  
- Bcrypt  

### Other Dependencies  
- Axios  
- Zod for schema validation  
- React Router DOM  
- Cloudinary (optional)  

---

## Installation Guide  

### Requirements  
- Node.js  
- MongoDB (or MongoDB Atlas URL)  

### Configure Environment Variables  
Rename `.env.example` to `.env` in both `backend` and `frontend` directories.  
Add your `MONGO_URL`, `JWT_SECRET`, `CLOUD_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SECRET`, and `PORT` to the backend `.env` file.  

If you don’t have Cloudinary, replace `cloudStorage` with `diskStorage` in `/backend/middleware/upload.js`.  

---

### Clone the Repository  

```bash
git clone https://github.com/Pankajkumar12345678/Book_Explorer.git
cd Book_Explorer
```

### Install Packages

## Backend:
```bash
cd backend
npm install
```

## Frontend:
```bash
cd ../frontend
npm install
```
## Start Backend
```bash
cd ../backend
node index.js
```
## Start Frontend
```bash
cd ../frontend
npm run dev

```
## http://localhost:5173

```bash
Book_Explorer/
  ├── backend/       # backend service code (includes scraping logic)
  └── frontend/      # frontend React app
```
## Deliverables

#### GitHub Repo with /backend and /frontend.

#### Scraping integrated into backend.

#### Database schema/migrations.

#### Clear README instructions for installation scraper (inside backend), and frontend.

#### Deployed app link (if available).

