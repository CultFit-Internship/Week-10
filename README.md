# CultCoach - Week 10: Auth, Onboarding & Exercise Library

Welcome to the Week 10 core features launch of **CultCoach**! This directory contains the complete user onboarding experience and the fully search-and-filter-capable exercise library. 

---

## 📂 Project Structure

```bash
Week-10/
├── backend/                  # Flask REST API
│   ├── app.py                # Server entry point
│   ├── config.py             # App & Database Config
│   ├── models.py             # User, Workout & Exercise Database schemas
│   ├── test_auth.py          # Backend authentication and profile unit tests
│   └── routes/
│       ├── auth.py           # Registration, Login, and Profile routes
│       └── workout.py        # Log and Workout management routes
│
└── frontend/                 # Expo React Native App
    ├── App.js                # React Native configuration and Navigation Router
    ├── api/                  # Axios configurations
    ├── context/
    │   └── AuthContext.js    # Auth states & backend API communication hooks
    ├── data/
    │   └── mockData.js       # App theme colours and 21+ mock exercises database
    └── screens/
        ├── RegisterScreen.js # 3-step animated onboarding wizard
        ├── ExerciseLibraryScreen.js # Grid view with dual filters and Search bar
        ├── ExerciseDetailScreen.js # Detailed instructions & start button overlay
        ├── HomeScreen.js
        ├── WorkoutLogScreen.js
        ├── LoginScreen.js
        └── ProfileScreen.js
```

---

## ✨ Features Implemented

### 📱 User Onboarding & Auth
* **3-Step Wizard Form**:
  - **Step 1: Account credentials**: Username, Email, Password inputs with client-side syntax checking.
  - **Step 2: Physics Attributes**: Form inputs capturing Height in cm and Weight in kg.
  - **Step 3: Goals & Experience Selection**: Styled chip selectors to set Experience Level (`Beginner`, `Intermediate`, `Advanced`) and Primary Goal.
* **Animated Progress Bar Indicator**: Smooth layout transition bar indicating completed steps using React Native `Animated` bindings.
* **JWT Storage**: Remembers tokens locally using `@react-native-async-storage/async-storage`.

### 🏋️ Full Exercise Library
* **21+ Movements Database**: Features descriptive detail records, secondary target muscle groups, difficulty tags, equipment types, and tips list.
* **Dual Filtering & Search**: Let the user filter by **Muscle Group** and **Difficulty** simultaneously while typing into the search bar.
* **Move Guide Detail Screen**: Beautiful page view overlay featuring a backdrop image, clear bulleted execution guides, and a "Start Workout" button.

---

## 🚀 Running the Apps

### 1. Setup & Run Backend

1. Navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Activate your virtual python environment and run the server:
   ```bash
   # On Windows:
   ..\Sample\workout-api\venv\Scripts\python.exe app.py
   ```
3. Run the automated integration test suite:
   ```bash
   ..\Sample\workout-api\venv\Scripts\python.exe test_auth.py
   ```

### 2. Setup & Run Frontend

1. Navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Start the Expo bundler:
   ```bash
   npm run start
   ```
