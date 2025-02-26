<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Create.jsx Component Documentation</h1>
<h2>Overview</h2>
<p>The <code inline="">Create.jsx</code> component is responsible for generating AI-based travel itineraries. It utilizes Google authentication, AI-based text generation, and Firebase Firestore for storing generated trips.</p>
<hr>
<h2>Component Breakdown</h2>

Module/Feature | Description | Key Points
-- | -- | --
Google Authentication | Authenticates users via Google using useGoogleLogin. Retrieves user profile on success. | - Uses OAuth login- Fetches user profile from Google- Stores user data in state
Form Management | Captures user input for trip details like destination, budget, and duration. | - Uses useState for form fields- Ensures all required fields are filled before submission
Google Places API | Provides autocomplete functionality for destination selection. | - Uses window.google.maps.places.Autocomplete- Auto-fills location data- Updates state on selection
AI Trip Generation | Sends user inputs to AI for trip itinerary generation. | - Uses chatSession.sendMessage- Waits for AI response- Stores generated plan in state
Firestore Storage | Saves user trip data along with AI-generated trip plans. | - Uses Firebase Firestore- Stores trip details under "AI-Trips" collection- Links trip to logged-in user
UI Feedback & Error Handling | Provides feedback on user actions using toast. Prevents submission if fields are missing. | - Displays success/failure messages- Shows loading state during API calls- Prevents empty submissions
Login Prompt | Displays a prompt if the user is not logged in. | - Uses a dialog box- Encourages Google Sign-In- Prevents unauthorized access

</body></html><!--EndFragment-->
</body>
</html>