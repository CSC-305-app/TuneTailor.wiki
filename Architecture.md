**Purpose:**

This section details the structure and components of the TuneTailor app, including the frontend and backend systems. It explains how the frontend interacts with the backend and third-party services (e.g., Spotify API and Firebase) to deliver personalized playlists seamlessly.

***

**Architecture:**

* User Interface (UI): Frontend built using Flutter and FlutterFlow, allowing cross-platform compatibility.
* Firebase Authentication: Manages user authentication with Spotify login.
* Spotify API: Handles user authorization, playlist creation, and data retrieval.
* Firestore Database: Stores user preferences and generated playlists.
* Firebase Dynamic Links: Allows for app deep linking and sharing functionalities.

***

**Frontend Architecture:**

The frontend of TuneTailor is developed using Flutter and FlutterFlow, adhering to a modular and clean architecture:
1. Main Components:
* UI Screens:
> * Login Page: Spotify login flow via Firebase Authentication.
> * Home Page: Displays options for users to generate playlists and view recent playlists.
> * Playlist Generation Page: Allows users to input preferences (e.g., favorite genres, mood).
> * Playlist Display Page: Shows the generated playlists, synced with the user’s Spotify account.
* Widgets:
> * Reusable components for buttons, text fields, and list views to maintain consistency across screens.
* State Management:
> * Managed locally for lightweight interactions using Flutter’s built-in setState.
2. Libraries and Tools Used:
* Flutter SDK: For building the app UI and managing user interactions.
* FlutterFlow: For rapid UI prototyping and Firebase integration.
* http package: For handling API calls to Spotify.
* Firebase packages: For Firebase Authentication and Firestore database operations.
3. User Interaction Flow:
* User opens the app and logs in via Spotify.
* Preferences are entered, and the app sends data to Firestore.
* Spotify API generates and syncs playlists, which are displayed to the user.

***

**Backend Architecture:**

The backend of TuneTailor relies on Firebase and Spotify API to provide secure and seamless integration:
1. Firebase Backend Services:
* Authentication:
> * Firebase Authentication is used to handle Spotify login via OAuth.
> * Ensures secure user authentication and session management.
* Firestore Database:
> * User preferences (e.g., genres, moods) are stored in Firestore collections.
> * Playlist metadata (e.g., playlist name, song IDs) is saved for retrieval.
2. Spotify API Integration:
* OAuth 2.0 Authentication:
> * The app connects to Spotify using Spotify’s OAuth 2.0 to gain access to the user’s account.
* Playlist Management:
> * Spotify API endpoints are used to create new playlists and populate them based on user preferences.
> * Data such as track names, artists, and playlist IDs are managed dynamically.
3. Third-Party Services:
* Spotify Web API:
> * Communicates with Spotify’s servers for playlist creation and data retrieval.
> * Key endpoints used include:
> > * /me (to retrieve user profile data).
> > * /playlists (to create and manage playlists).
> > * /search (to find songs based on user preferences).

***

**Summary of Key Interactions:**

1. The frontend captures user inputs and sends them to the Firestore database.
2. Firebase Authentication securely handles user login via Spotify.
3. Spotify API processes playlist generation and syncs the result with the user’s Spotify account.
4. Data flows back to the frontend, displaying the generated playlist to the user.

By combining Flutter for the frontend, Firebase for backend services, and the Spotify API for music integration, TuneTailor delivers a smooth and responsive playlist generation experience for Spotify users.