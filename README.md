# hanzzan

Full-stack mobile group and meal-matching application built with **Flutter** and **Node.js (Express + MySQL)** for the 2024 HY-End 2nd Project Competition.

[![hanzzan Demo Video](https://img.youtube.com/vi/GvibS8MfoNA/hqdefault.jpg)](https://www.youtube.com/watch?v=GvibS8MfoNA)

Presentation & demo video: [함께해서 행복한 밥 한 끼, 한짠 (YouTube)](https://www.youtube.com/watch?v=GvibS8MfoNA)

## Repository Structure

- **Flutter Client (`lib/`):** Core screens (`main_screen.dart`, `room_screen.dart`, `profile_screen.dart`, `profile_edit_screen.dart`) and user models (`UserInfo/`)
- **Backend API (`backend/`):** Express REST API (`server.js`, `src/routes/`) for email auth, login, users, and meetings (`MySQL`, `Nodemailer`, `bcrypt`)

## Running Locally

### Client
```bash
flutter pub get
flutter run
```

### Backend
```bash
cd backend
npm install
npm start
```
