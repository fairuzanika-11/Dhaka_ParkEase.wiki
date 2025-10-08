1. Introduction
1.1. Purpose: State that this document describes the high-level design, architecture, and technical blueprint for the Dhaka ParkEase application, based on the requirements outlined in the SRS.
1.2. Scope: The scope of this design includes the backend REST API, the frontend React web application, and the database schema.
1.3. References: Link to your SRS, Trello board, and any other relevant documents.
2. System Overview & Architecture
(This is where you document the decisions from your kick-off meeting)
2.1. Architectural Style: Describe the Client-Server model and the choice of a RESTful API.
2.2. Technology Stack: List the MERN stack and other key libraries.
2.3. System Diagram: (Crucial Step) Create a simple diagram showing how the pieces connect.
Example Diagram Text:
[User's Browser (React App)] <--> [Internet (HTTPS/REST API Calls)] <--> [Backend Server (Node.js/Express)] <--> [Database (MongoDB)]
3. Data Design (The Database Schema)
This is where you define your Mongoose models. Be explicit.
3.1. User Schema:
name: String, required
email: String, required, unique
password: String, required (will be hashed)
role: String, required, enum: ['driver', 'owner', 'attendant']
createdAt: Date, default: Date.now
3.2. ParkingListing Schema:
ownerId: ObjectId, ref: 'User', required
name: String, required
address: String, required
location: GeoJSON Point (for map coordinates)
hourlyRate: Number, required
totalSpots: Number, required
photos: [String] (array of image URLs)
3.3. Booking Schema:
driverId: ObjectId, ref: 'User', required
listingId: ObjectId, ref: 'ParkingListing', required
startTime: Date, required
endTime: Date, required
totalCost: Number, required
status: String, enum: ['pending', 'confirmed', 'active', 'completed', 'cancelled'], default: 'confirmed'
qrCodeValue: String (the unique booking ID)
4. Component & Module Design
Break down the client and server into their key parts.
4.1. Backend (/server):
/routes: Defines API endpoints and links them to controllers.
/controllers: Contains the business logic for each route (e.g., authController.js, bookingController.js).
/models: Contains the Mongoose schemas defined in the Data Design section.
/middleware: For shared logic like JWT verification (authMiddleware.js).
4.2. Frontend (/client):
/pages: Major screens of the app (e.g., HomePage, LoginPage, BookingPage).
/components: Reusable UI elements (e.g., Button, Map, ListingCard).
/hooks: Custom hooks for shared logic (e.g., useAuth for managing user state).
/api: A central file for making Axios calls to the backend.
5. API Design (The Contract)
Define the most important API endpoints. This is the contract between your frontend and backend teams.
Authentication:
POST /api/auth/register - Creates a new user.
POST /api/auth/login - Logs in a user and returns a JWT.
Parking Spots:
GET /api/spots - Gets all parking listings.
GET /api/spots/:id - Gets details for a single listing.
POST /api/spots - (Owner only) Creates a new listing.
Bookings:
POST /api/bookings - (Driver only) Creates a new booking.
GET /api/bookings/my-bookings - (Driver only) Gets the current user's bookings.
PATCH /api/bookings/:id/check-in - (Attendant only) Updates a booking's status to 'active'.
6. Security Design
Authentication: Describe how JWTs will be generated on login and sent with every protected API request in the Authorization header.
Authorization: Explain role-based access. For example, the POST /api/spots endpoint will be protected by middleware that checks if user.role === 'owner'.
Data Security: Mention that passwords will be hashed using bcrypt and sensitive keys will be stored in .env files.