# LeafyLedger Login Page

The Login Page serves as the secure entry point for the application, supporting multiple authentication methods and providing a seamless onboarding experience.

## Authentication Methods

The page handles three primary user actions:
1.  **Standard Login:** Email and password authentication.
2.  **Registration:** New account creation requiring First Name, Last Name, Email, and Password.
3.  **Google OAuth:** One-click login/signup integration with Google.

## UI / UX Design

### Split Layout
The page uses a modern split-screen layout:
-   **Left Panel (Visual):** A rich, gradient-heavy visual area that reinforces the product value proposition ("Plan smarter gardens..."). It features a live "Growth Timeline Preview" widget that visually demonstrates the core simulation concept (Seed -> Growth -> Peak -> End).
-   **Right Panel (Form):** A clean, focused form area for user input.

### Dynamic Forms
The form dynamically toggles between "Sign in" and "Create Account" modes without navigating away, preserving context.

### Visual Components
-   **Growth Timeline Preview:** A stylized progress bar component on the left panel that animates or displays the stages of plant growth, giving users a taste of the internal dashboard visualization.
-   **Background Blobs:** Animated background elements using the application's signature Green/Blue/Amber color palette.

## Technical Implementation
-   **Path:** `src/pages/LoginPage.tsx`
-   **Component:** `LoginPage`
-   **Dependencies:**
    -   `react-router-dom`: For navigation (`useNavigate`).
    -   `@react-oauth/google`: For handling the Google Sign-In flow (`useGoogleLogin`).
-   **State:**
    -   `isRegistering`: Boolean toggle between Login and Register views.
    -   Form fields: `email`, `password`, `firstName`, `lastName`.
-   **API Integration:**
    -   POST `/auth/login`: Authenticate existing user.
    -   POST `/auth/register`: Create new user.
    -   POST `/auth/google`: Verify Google token with backend.
