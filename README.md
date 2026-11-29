# Health Nest

A personalized medicine and health reminder web application built with the MERN stack. Helps users and families track daily medication schedules, receive refill alerts, monitor weekly adherence, and organize doctor appointments and lab tests.

<img width="1470" height="809" alt="Dashboard" src="https://github.com/user-attachments/assets/f5ad3950-aba1-49a5-b2f9-fa2c986a115a" />

## Features

- Multi-user & family member health profile management
- Medication database, prescribed medicine tracking, and alternate medicine lookup
- Dose scheduling and daily intake logging (`Taken`, `Early`, `Late`, `Missed`)
- **Refill alerts** when remaining medicine stock drops below a set threshold
- **Weekly adherence reports** comparing expected vs. taken/missed doses and success rate
- **Appointments & lab tests** scheduling and history tracking per profile
- Symptom checker for quick health reference

## My Contributions

- **Refill Alert System (`GET /api/refill-alerts/:userId`):** Implemented low-stock filtering across active prescriptions (`remainingQuantity <= refillAlertAt`) with populated medicine and family member details, plus the dashboard alert UI.
- **Weekly Progress Reports (`POST /api/weekly-report/generate`):** Built the 7-day adherence report generator that computes expected doses, taken/missed counts, weekly `successRate`, and previous week comparison (`lastWeeksRate`), along with the Weekly Reports UI.
- **Appointments & Lab Tests (`GET/POST /api/appointments`, `GET/POST /api/tests`):** Implemented backend endpoints and frontend views to schedule doctor visits, log lab test results, and track history per user or family member.

## Built With

MongoDB, Express.js, React, Node.js (MERN Stack), Vite, Lucide React

## How to Run

1. Make sure **Node.js** and **MongoDB** are installed and running locally on `mongodb://127.0.0.1:27017`.
2. Start the backend:
   ```bash
   cd backend
   npm install
   npm start
   ```
3. Start the frontend in a separate terminal:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```
4. Open the local URL shown in the terminal (typically `http://localhost:5173`).

## Team

Oishee (me), Hasanul Bashar, Rufaiyah Islam

Original team repository: [Hasanul-Bashar/cse370-Project](https://github.com/Hasanul-Bashar/cse370-Project)
