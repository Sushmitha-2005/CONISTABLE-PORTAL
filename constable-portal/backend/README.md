# Constable Portal Backend

Backend API server for the Personal Constable Portal application.

## Features

- User authentication and registration
- Complaint management system
- FIR (First Information Report) handling
- Case tracking and updates
- GPS location tracking
- File upload functionality
- RESTful API endpoints

## Tech Stack

- Node.js
- Express.js
- bcrypt (password hashing)
- JWT (JSON Web Tokens)
- Multer (file uploads)
- CORS

## Installation

1. Clone the repository
2. Navigate to the backend directory:
   ```bash
   cd constable-portal/backend
   ```
3. Install dependencies:
   ```bash
   npm install
   ```

## Configuration

1. Copy the environment variables template:
   ```bash
   cp .env.example .env
   ```
2. Update the `.env` file with your configuration:
   - Set a strong JWT_SECRET
   - Configure PORT if needed
   - Set other environment variables as required

## Running the Server

### Development
```bash
npm run dev
```

### Production
```bash
npm start
```

## API Endpoints

### Authentication
- `POST /api/register` - User registration
- `POST /api/login` - User login

### Complaints
- `POST /api/complaints` - Create complaint
- `GET /api/complaints` - Get complaints
- `PUT /api/complaints/:id/status` - Update complaint status

### FIRs
- `POST /api/firs` - Create FIR
- `GET /api/firs` - Get FIRs
- `PUT /api/firs/:id` - Update FIR

### Cases
- `POST /api/cases` - Create case update
- `GET /api/cases` - Get case updates

### GPS Tracking
- `POST /api/location` - Update location
- `GET /api/locations` - Get all locations (admin/officer only)
- `GET /api/location` - Get user's location

### File Upload
- `POST /api/upload` - Upload files
- `GET /api/uploads` - Get uploads
- `DELETE /api/uploads/:id` - Delete upload

## Security Notes

- JWT tokens are used for authentication
- Passwords are hashed using bcrypt
- File uploads are limited and stored in the uploads directory
- CORS is configured for cross-origin requests

## Deployment

This backend is configured for deployment to Render. See `RENDER_DEPLOYMENT.md` for detailed deployment instructions.

## Database

Currently uses in-memory storage for demonstration purposes. In production, you should implement a proper database solution (MongoDB, PostgreSQL, etc.).

## File Storage

Files are stored in the `uploads/` directory. For production deployments, consider using cloud storage services like AWS S3.