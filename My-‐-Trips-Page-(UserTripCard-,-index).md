
## UserTripCard

| **Step** | **Workflow Description** |
|---------|---------------------------|
| **1. Component Initialization** | `UserTripCardItem` receives a `trip` object as a prop. |
| **2. State Setup** | Uses `useState` to manage `photoUrl`, `isLoading`, and `hasError`. |
| **3. useEffect Hook Execution** | Calls `GetPlacePhoto()` when `trip` changes, with a cleanup function resetting state on unmount. |
| **4. Fetching Place Photo (`GetPlacePhoto`)** | Initiates API call to `GetPlaceDetails` with `textQuery` set to `trip.userLocation.destination.label`. |
| **5. Handling API Response** | Extracts the 4th (`photos[3]`) or fallback (`photos[0]`) image from the response. |
| **6. Image URL Construction** | Replaces `{NAME}` in `PHOTO_REF_URL` with the retrieved photo name. |
| **7. Error Handling in API Call** | If API call fails or no photo is found, `setHasError(true)` is triggered. |
| **8. Rendering Card UI** | Renders a responsive trip card with destination details. |
| **9. Image Display Logic** | If `isLoading`, shows a loading state; else, displays `photoUrl` or `/trip.jpg`. |
| **10. Handling Image Load Failures** | If an image fails to load, `handleImageError` replaces it with `/trip.jpg`. |
| **11. Navigation Setup** | Uses `Link` from `react-router-dom` to navigate to `/view-trip/:tripId` when clicked. |

## Index file

| **Step** | **Process** | **Description** |
|---------|-----------|----------------|
| **1** | Initialize State | `useState` initializes `userTrips` to store user trips. |
| **2** | Trigger Effect | `useEffect` calls `GetUserTrips()` when the component mounts. |
| **3** | Retrieve User Data | Gets the user object from `localStorage` and parses it. |
| **4** | Redirect if No User | If `user` is `null`, navigates to the homepage (`'/'`). |
| **5** | Query Firestore | Creates a Firestore query to fetch trips where `userEmail` matches the logged-in user. |
| **6** | Fetch Data | Calls `getDocs(q)` to retrieve the trip documents from Firestore. |
| **7** | Reset State | Clears `userTrips` before populating new data. |
| **8** | Update State | Iterates through the `querySnapshot`, logs each document, and updates `userTrips` using `setUserTrips()`. |
| **9** | Render UI | Displays **My Trips** heading and a responsive grid layout. |
| **10** | Check Data Availability | If `userTrips` has data, maps trips to `UserTripCardItem` components. |
| **11** | Show Skeleton Loader | If no trips are found, displays 10 animated skeleton placeholders. |
| **12** | Apply UI Enhancements | Uses **Tailwind CSS** for styling, layout adjustments, and animations. |
