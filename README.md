# EduManage

Modern full-stack learning management system built with the MERN stack. Students enroll in courses, submit assignments, and track progress. Instructors create content, manage assessments, and grade work. Admins oversee approvals, users, and platform activity.

[![License](https://img.shields.io/github/license/NadeemZahid701/LMS-PROJECT?style=for-the-badge)](LICENSE.md)
[![Repo](https://img.shields.io/badge/github-LMS--PROJECT-181717?style=for-the-badge&logo=github)](https://github.com/NadeemZahid701/LMS-PROJECT)
[![Stack](https://img.shields.io/badge/stack-MERN-0f766e?style=for-the-badge)](https://www.mongodb.com/mern-stack)

## About The Project

EduManage is an educational management platform for organizing courses, users, submissions, attendance, grades, and messaging in one system. It uses role-based access control and a clean UI so each user type sees the tools relevant to their workflow. The project demonstrates full-stack architecture with secure authentication, file uploads, validation, and dashboard-driven management.

## Highlights

- Role-based login and protected routes for students, instructors, and admins
- Course publishing, enrollment, and approval workflow
- Assignment upload, submission review, grading, and feedback
- Attendance tracking and analytics-ready reporting
- Internal messaging between students and instructors
- Secure file uploads for documents, profiles, materials, and submissions

## Tech Stack

- Frontend: React 18, React Router, Tailwind CSS, Headless UI, Axios, React Hot Toast, Heroicons
- Backend: Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs, Express Validator, Multer, Nodemailer, Socket.IO

## Built With

- React 18, React Router, Tailwind CSS, Headless UI, Axios, React Hot Toast, Heroicons
- Node.js, Express.js, MongoDB, Mongoose, JWT, bcryptjs, Express Validator, Multer

## Screenshots

The repository does not include exported screenshots yet. If you want to add them later, place images in a folder like `docs/screenshots/` and link them here.

## Getting Started

### Prerequisites

- Node.js 16 or higher
- npm or pnpm
- MongoDB (local or MongoDB Atlas)

### Installation

1. Clone the repo
   ```bash
   git clone https://github.com/NadeemZahid701/LMS-PROJECT.git
   cd LMS-PROJECT
   ```

2. Backend setup
   ```bash
   cd backend
   npm install
   ```

3. Configure backend environment (`.env`)
   ```
   NODE_ENV=development
   PORT=5000
   MONGODB_URI=mongodb://127.0.0.1:27017/edumanage_db
   JWT_SECRET=your_super_secret_key_here_make_it_long
   JWT_EXPIRES_IN=7d
   ADMIN_EMAIL=admin@edumanage.com
   ADMIN_PASSWORD=SecureAdminPassword123!
   ADMIN_FIRST_NAME=System
   ADMIN_LAST_NAME=Administrator
   EMAIL_FROM=noreply@edumanage.com
   EMAIL_HOST=smtp.gmail.com
   EMAIL_PORT=587
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASS=your_app_password
   MAX_FILE_SIZE=10485760
   UPLOAD_PATH=./uploads
   CLIENT_URL=http://localhost:3000
   ```

4. Start backend
   ```bash
   npm run dev
   ```

5. Frontend setup (new terminal)
   ```bash
   cd frontend
   npm install
   npm start
   ```

App runs at http://localhost:3000.

## Usage

- **Students:** Register, browse courses, enroll, access materials, submit assignments, track grades/attendance, message instructors
- **Instructors:** Verify account, create courses, upload content, manage enrollments, create/grade assignments, track attendance
- **Admins:** Approve instructors, approve courses, manage users, view analytics

Example student flow: Register → Browse courses → Enroll → Submit assignment → View grade.

## Features

- User authentication with JWT and role-based access
- Instructor verification workflow with document upload
- Course creation, approval, and enrollment with capacity management
- Assignment submissions (file and text) with grading and feedback
- Attendance tracking with status options and reporting
- Internal messaging between students and instructors
- Personalized role-specific dashboards
- File upload with validation and secure storage
- Password hashing with bcryptjs
- Input validation on all endpoints

## Project Structure

```
LMS-PROJECT/
├── backend/
│   ├── models/         # MongoDB schemas
│   ├── routes/         # API endpoints
│   ├── middleware/     # Auth and validation
│   ├── scripts/        # Admin seeding
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   ├── package.json
│   └── tailwind.config.js
└── README.md
```

## Scripts

- **Backend:** `npm run dev` (start dev server with nodemon)
- **Backend:** `npm run create-admin` (seed initial admin user, if script exists)
- **Frontend:** `npm start` (start Vite dev server)
- **Frontend:** `npm run build` (production build)

## Roadmap

- [x] User authentication and role-based access
- [x] Course management with approvals
- [x] Assignment submission and grading
- [x] Attendance tracking
- [ ] Add unit and integration tests
- [ ] Implement automated email notifications
- [ ] Enhance analytics and reporting dashboards
- [ ] Add file storage to cloud (AWS S3 or similar)
- [ ] Improve mobile responsiveness
- [ ] Add two-factor authentication

## Contributing

Contributions are welcome. Fork the repo, create a feature branch, commit your changes, and open a pull request.

```bash
git checkout -b feature/YourFeature
git commit -m 'Add YourFeature'
git push origin feature/YourFeature
```

## License

Distributed under the MIT License. See `LICENSE.md` for more information.

## Contact

Tuman Sutradhar

- GitHub: [@tumansutradhar](https://github.com/tumansutradhar)
- Email: connect.tuman@gmail.com
- LinkedIn: [Tuman Sutradhar](https://www.linkedin.com/in/tumansutradhar/)

Project Link: [https://github.com/NadeemZahid701/LMS-PROJECT](https://github.com/NadeemZahid701/LMS-PROJECT)

## Acknowledgments

- MERN stack documentation and tutorials
- Tailwind CSS and Headless UI community
- MongoDB and Mongoose resources
- JWT authentication best practices
- Educational technology inspiration
