**Purpose**

The Firestore database schema in TuneTailor organizes and structures the data to enable app functionality. The database contains multiple collections with related documents to handle survey responses, user activity, playlist management, and user authentication.

***

**Database Diagram**

The Firestore database is organized into five main collections:
1. Surveyresponse
2. google_users
3. page_visits
4. playlists
5. users

Each collection contains uniquely identified documents that store the corresponding fields and data.

***

**Collections and Documents**

1. Surveyresponse

The Surveyresponse collection captures user survey feedback data. Each document corresponds to a single survey response, identifiable by a unique auto-generated ID. The document contains four numerical fields (rating_question1, rating_question2, rating_question3, rating_question4) for storing ratings provided by the user. An additional userID field holds the user identifier to link the survey response to a specific user.

2. google_users

The google_users collection is used to track Google sign-up statistics. It contains a single document, Google_Signup_Count, with a field google_users that holds an integer value representing the total count of users who signed up using Google authentication.

3. page_visits

The page_visits collection logs user activity across different pages in the app. Each document represents a visit event and includes the following:
* most_recent_visit – a timestamp marking the latest visit to a page.
* name_of_page – the name of the page visited.
* num_of_visits – a counter tracking the total visits to that page.
* user_id – a user identifier linking the document to the users collection.

4. playlists

The playlists collection manages user-created playlists. Each document represents a unique playlist and includes:
* Title – the name of the playlist.
* created – a timestamp indicating when the playlist was created.
* user – a reference linking the playlist to the user who created it.

This collection establishes a direct relationship with the users collection by associating playlists with their respective owners.

5. users

The users collection holds user profile data and preferences. Each document represents a single user account, identified by a unique user ID (uid). The document includes fields such as:
* email – the user’s email address.
* display_name – the user’s display name.
* bio – a user-defined bio field.
* spotifyUserID – the identifier for linking the user’s Spotify account.
* playlistRef – a reference linking to user-specific playlists in the playlists collection.
* created_time – a timestamp marking when the user profile was created.
* signoutCount – a numerical value tracking the number of times the user signed out.

Additionally, the users collection can contain a sub-collection called preferences, used to store artist and genre preferences for enhanced personalization.

***

JSON Schema

Below is the standard JSON representation of the TuneTailor Firestore schema:

**Purpose**

The Firestore database schema in TuneTailor organizes and structures the data to enable app functionality. The database contains multiple collections with related documents to handle survey responses, user activity, playlist management, and user authentication.

***

**Database Diagram**

The Firestore database is organized into five main collections:
1. Surveyresponse
2. google_users
3. page_visits
4. playlists
5. users

Each collection contains uniquely identified documents that store the corresponding fields and data.

***

**Collections and Documents**

1. Surveyresponse

The Surveyresponse collection captures user survey feedback data. Each document corresponds to a single survey response, identifiable by a unique auto-generated ID. The document contains four numerical fields (rating_question1, rating_question2, rating_question3, rating_question4) for storing ratings provided by the user. An additional userID field holds the user identifier to link the survey response to a specific user.

2. google_users

The google_users collection is used to track Google sign-up statistics. It contains a single document, Google_Signup_Count, with a field google_users that holds an integer value representing the total count of users who signed up using Google authentication.

3. page_visits

The page_visits collection logs user activity across different pages in the app. Each document represents a visit event and includes the following:
* most_recent_visit – a timestamp marking the latest visit to a page.
* name_of_page – the name of the page visited.
* num_of_visits – a counter tracking the total visits to that page.
* user_id – a user identifier linking the document to the users collection.

4. playlists

The playlists collection manages user-created playlists. Each document represents a unique playlist and includes:
* Title – the name of the playlist.
* created – a timestamp indicating when the playlist was created.
* user – a reference linking the playlist to the user who created it.

This collection establishes a direct relationship with the users collection by associating playlists with their respective owners.

5. users

The users collection holds user profile data and preferences. Each document represents a single user account, identified by a unique user ID (uid). The document includes fields such as:
* email – the user’s email address.
* display_name – the user’s display name.
* bio – a user-defined bio field.
* spotifyUserID – the identifier for linking the user’s Spotify account.
* playlistRef – a reference linking to user-specific playlists in the playlists collection.
* created_time – a timestamp marking when the user profile was created.
* signoutCount – a numerical value tracking the number of times the user signed out.

Additionally, the users collection can contain a sub-collection called preferences, used to store artist and genre preferences for enhanced personalization.

***

JSON Schema

Below is the standard JSON representation of the TuneTailor Firestore schema:

**Purpose**

The Firestore database schema in TuneTailor organizes and structures the data to enable app functionality. The database contains multiple collections with related documents to handle survey responses, user activity, playlist management, and user authentication.

***

**Database Diagram**

The Firestore database is organized into five main collections:
1. Surveyresponse
2. google_users
3. page_visits
4. playlists
5. users

Each collection contains uniquely identified documents that store the corresponding fields and data.

***

**Collections and Documents**

1. Surveyresponse

The Surveyresponse collection captures user survey feedback data. Each document corresponds to a single survey response, identifiable by a unique auto-generated ID. The document contains four numerical fields (rating_question1, rating_question2, rating_question3, rating_question4) for storing ratings provided by the user. An additional userID field holds the user identifier to link the survey response to a specific user.

2. google_users

The google_users collection is used to track Google sign-up statistics. It contains a single document, Google_Signup_Count, with a field google_users that holds an integer value representing the total count of users who signed up using Google authentication.

3. page_visits

The page_visits collection logs user activity across different pages in the app. Each document represents a visit event and includes the following:
* most_recent_visit – a timestamp marking the latest visit to a page.
* name_of_page – the name of the page visited.
* num_of_visits – a counter tracking the total visits to that page.
* user_id – a user identifier linking the document to the users collection.

4. playlists

The playlists collection manages user-created playlists. Each document represents a unique playlist and includes:
* Title – the name of the playlist.
* created – a timestamp indicating when the playlist was created.
* user – a reference linking the playlist to the user who created it.

This collection establishes a direct relationship with the users collection by associating playlists with their respective owners.

5. users

The users collection holds user profile data and preferences. Each document represents a single user account, identified by a unique user ID (uid). The document includes fields such as:
* email – the user’s email address.
* display_name – the user’s display name.
* bio – a user-defined bio field.
* spotifyUserID – the identifier for linking the user’s Spotify account.
* playlistRef – a reference linking to user-specific playlists in the playlists collection.
* created_time – a timestamp marking when the user profile was created.
* signoutCount – a numerical value tracking the number of times the user signed out.

Additionally, the users collection can contain a sub-collection called preferences, used to store artist and genre preferences for enhanced personalization.

***

JSON Schema

Below is the standard JSON representation of the TuneTailor Firestore schema:
```
{
  "Surveyresponse": {
    "DocumentID": {
      "rating_question1": 1,
      "rating_question2": 1,
      "rating_question3": 1,
      "rating_question4": 1,
      "userID": "user_12345"
    }
  },
  "google_users": {
    "Google_Signup_Count": {
      "google_users": 42
    }
  },
  "page_visits": {
    "DocumentID": {
      "most_recent_visit": "2024-11-11T21:44:37Z",
      "name_of_page": "Collection",
      "num_of_visits": 2,
      "user_id": "user_12345"
    }
  },
  "playlists": {
    "DocumentID": {
      "Title": "test",
      "created": "2024-11-18T14:33:23Z",
      "user": "/users/MUj2nfxLjeBDQSkZRmtMouTkCX2"
    }
  },
  "users": {
    "uid": {
      "email": "niofeno@gmail.com",
      "display_name": "niofeno",
      "bio": "",
      "spotifyUserID": "steelered07",
      "playlistRef": "/playlists/fS5nWlg26r9uPtE4jCsVd",
      "created_time": "2024-12-14T15:57:22Z",
      "signoutCount": 0,
      "preferences": {
        "favorite_artists": [],
        "favorite_genres": []
      }
    }
  }
}
```
***

**Summary**

This Firestore schema ensures TuneTailor can efficiently store, retrieve, and manage user data, preferences, playlists, and survey feedback. Relationships between collections, such as linking playlists to user profiles, allow seamless data querying for core app functionalities like personalization and Spotify integration.

***

**Summary**

This Firestore schema ensures TuneTailor can efficiently store, retrieve, and manage user data, preferences, playlists, and survey feedback. Relationships between collections, such as linking playlists to user profiles, allow seamless data querying for core app functionalities like personalization and Spotify integration.
