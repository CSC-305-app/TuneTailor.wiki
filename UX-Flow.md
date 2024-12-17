**Purpose**

The UX flow details the navigation, interactions, and transitions across the TuneTailor app. This section defines how users move between screens, complete tasks like creating playlists, managing preferences, and linking accounts, and how the interface supports smooth interactions.

***

**Wireframes**

Below are the wireframes representing each screen in the TuneTailor app. Each wireframe is annotated to indicate user actions, button placements, and navigational flows.

1. Settings Page

* Purpose: Allows users to manage their account settings.
* Features:
* > Delete Account: Triggers account deletion confirmation.
* > Survey: Redirects to a satisfaction survey.
* > Link Spotify Account: Prompts Spotify OAuth for integration.

2. Survey Page

* Purpose: Collects user feedback through ratings and satisfaction scores.
* Features:
> * Slider-based questions on ease of use, satisfaction, and recommendation.
> * Submit: Saves survey data and redirects back to Settings.

3. User Profile

* Purpose: Displays user information and preferences.
* Features:
> * Editable user profile details (Display Name, Bio).
> * Manage preferences:
> > * Change Artist Preferences.
> > * Change Genre Preferences.
> * View Spotify playlists:
> > * Get My Spotify Playlists.
> * Logout functionality:
> > * Sign Out.

4. Signup/Login

* Purpose: Provides user authentication.
* Features:
> * Email/Password fields for manual sign-in.
> * Google OAuth integration for seamless sign-in.
> * Log in: Proceeds to onboarding or home screen.

5. Onboarding Screen

* Purpose: Captures additional user details after sign-up.
* Features:
> * First Name, Last Name, and Username inputs.
> * Birthday input.
> * Next: Redirects to Artist Preferences.

6. Artist Preferences

* Purpose: Allows users to select favorite artists.
* Features:
> * List of favorite artists displayed as editable entries.
> * Option to Add New Artist.

7. Genre Preferences

* Purpose: Collects users’ genre preferences.
* Features:
> * Multiple-choice genre selection with a minimum requirement (e.g., at least three genres).
> * Confirm Selection: Saves preferences and redirects.

8. Playlist Creation

* Purpose: Provides playlist customization and management tools.
* Features:
> * Add songs to a custom playlist.
> * Access user-specific playlists from Collection.

9. My Playlists

* Purpose: Displays all user-created and imported playlists.
* Features:
> * Playlist List: View and select playlists.
> * Transition to Playlist Modify for detailed playlist editing.

10. Playlist Modify

* Purpose: Allows detailed editing of playlists.
* Features:
> * Add, remove, or modify tracks within a playlist.
> * Push playlists to Spotify using the Push to Spotify button.

11. Track Search

* Purpose: Search for songs to add to playlists.
* Features:
> * Search results displayed as a list.
> * Option to add selected tracks to playlists.

12. Remove Playlist / Track

* Purpose: Enables deletion of playlists or individual tracks.
* Features:
> * Confirmation prompts for removal actions.

13. Push to Spotify

* Purpose: Syncs a custom playlist with Spotify.
* Features:
> * Push to Spotify: Syncs playlist content.
> * Cancel Push: Aborts the operation.

***

**App Screen Flow**

1. Launch/Start Screen
* Action: User chooses between Signup or Login.
> * Sign Up: Redirects to Onboarding screen.
> * Login: Redirects to User Profile or Playlist Creation.
2. Onboarding Flow
* Enter user details: First Name, Last Name, Birthday, Username.
* Proceed to Artist Preferences → Genre Preferences → Playlist Creation.
3. Settings Navigation
* From Settings Page, users can:
> * Survey → Submit feedback → Return to Settings.
> * Link Spotify Account → OAuth → Return to Settings.
4. User Profile Management
* Access the User Profile screen.
> * Update preferences: Change Artist Preferences or Genre Preferences.
> * Fetch Spotify playlists: Redirect to Playlist Collection.
5. Playlist Management
* Playlist Creation: Add new songs or create a tailored playlist.
* Collection: View existing playlists.
* Select a playlist to modify:
> * Add/Remove tracks.
> * Push to Spotify.
6. Track Search
* Search for a song to add to a playlist.
* Confirm addition → Return to Playlist Modify.
7. Delete Actions
* Delete playlists or individual tracks via confirmation prompts.

***

Key UX Interaction Notes

* Seamless Integrations: Spotify OAuth login and playlist push functionality.
* Feedback Collection: Built-in survey for app improvement.
* Personalization: Artist and genre preferences, custom playlists.
* Error Prevention: Confirmation dialogs for deletions.
* Multiple Pathways: Users can return to Settings, Profile, or Playlist Collection from most screens.

This structure ensures a clear, consistent, and intuitive user experience across TuneTailor. Each interaction is mapped with user-centric design principles for smooth navigation and functional efficiency.