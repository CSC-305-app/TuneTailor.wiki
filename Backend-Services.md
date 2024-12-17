**Purpose**

This section describes the backend services integrated into TuneTailor, including authentication configurations, cloud functions, database security rules, analytics metrics, and any remote configuration utilized to maintain app performance and scalability.

***

**Authentication**

Service Used: Firebase Authentication

Methods Configured

* Email/Password Authentication: Users can sign up and log in using their email and password. This is implemented for basic user account management.
* Google Sign-In: Integrated using Firebase Authentication and OAuth2. Google accounts allow users to sign in seamlessly.

Custom Rules and Integrations

* The google_users collection in Firestore tracks users who sign up using Google, incrementing the count with each new registration.
* Cloud Functions validate new sign-ins and send a welcome email after successful authentication.

Implementation Notes

OAuth Configuration:
* Client ID: Configured via Firebase for the OAuth2 flow.
* Redirect URI: https://tune-tailor-z08x0g.flutterflow.app/
* Custom Welcome Email: Triggered via a Cloud Function (sendemailtouser) when a new user signs up successfully.

***

**Cloud Functions**

Service Used: Google Cloud Functions

Overview of Cloud Functions

The following cloud functions are deployed for TuneTailor:
1. sendemailtouser
* Purpose: Sends a welcome email when a new user account is created.
* Trigger: Triggered automatically after a new account is registered.
* Code:
```
const sgMail = require('@sendgrid/mail');
sgMail.setApiKey("SENDGRID_API_KEY");

exports.sendWelcomeEmail = (req, res) => {
  const { to, subject, body } = req.body;

  const msg = {
    to: to,
    from: 'welcome@tunetailor.com',
    subject: subject,
    text: body,
  };

  sgMail.send(msg)
    .then(() => res.status(200).send({ status: 'success', message: 'Email sent successfully' }))
    .catch((error) => res.status(500).send({ status: 'error', message: error.message }));
};
```
2. refreshspotifytoken
* Purpose: Refreshes the Spotify access token when it expires.
* Trigger: Triggered manually via HTTP request from the app.
* Code:
```
const axios = require('axios');

exports.refreshSpotifyToken = (req, res) => {
  const { refresh_token, client_id, client_secret } = req.body;

  const params = new URLSearchParams();
  params.append('grant_type', 'refresh_token');
  params.append('refresh_token', refresh_token);

  axios.post('https://accounts.spotify.com/api/token', params, {
    headers: {
      Authorization: `Basic ${Buffer.from(`${client_id}:${client_secret}`).toString('base64')}`,
      'Content-Type': 'application/x-www-form-urlencoded',
    }
  }).then(response => {
    res.status(200).send(response.data);
  }).catch(error => {
    res.status(500).send(error.message);
  });
};
```
3. processtracks
* Purpose: Processes and analyzes track data from Spotify playlists for custom recommendations.
* Trigger: HTTP request initiated when the app loads or updates a playlist.

***

**Database Security**

Service Used: Firebase Firestore Security Rules

Security Rules Configuration

Firestore rules ensure data privacy and restrict unauthorized access.
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Allow read/write access to authenticated users only
    match /{document=**} {
      allow read, write: if request.auth != null;
    }

    // Specific rule for user data
    match /users/{userId} {
      allow read: if request.auth.uid == userId;
      allow write: if request.auth.uid == userId;
    }

    // Rules for playlists
    match /playlists/{playlistId} {
      allow read, write: if request.auth != null;
    }

    // Rules for page visits (for analytics)
    match /page_visits/{visitId} {
      allow write: if request.auth != null;
    }

    // Rule for survey submissions
    match /Surveyresponse/{responseId} {
      allow write: if request.auth != null;
    }
  }
}
```
Key Notes:
* Only authenticated users can read or write data.
* Users can access their own data in the users collection.
* Playlist data and survey submissions are globally writable for logged-in users.

***

**Metrics/Analytics**

Service Used: Firebase Analytics

What’s Tracked

1. User Sign-Ups: Tracked via Google sign-up counts stored in the google_users collection.
2. Page Visits: Tracked and stored in the page_visits collection with the following fields:
* most_recent_visit: Timestamp of the latest visit.
* name_of_page: Name of the page visited.
* num_of_visits: Visit count for that page.
* user_id: User reference for tracking user-specific analytics.
3. Survey Responses: Logged in the Surveyresponse collection to analyze app satisfaction metrics.
4. Playlist Creations: Monitored through the playlists collection to track user activity and playlist generation.

Custom Events: Firebase Analytics is configured to trigger custom events for critical actions like:
* Playlist creation
* Track addition/removal
* Linking Spotify accounts
* Survey submissions

***

**Summary**

The backend services of TuneTailor leverage Firebase Authentication, Google Cloud Functions, Firestore Security Rules, and Firebase Analytics.. Together, these services ensure robust authentication, secure data storage, insightful metrics, and flexible app updates. Cloud Functions extend the app’s capabilities by handling email automation, Spotify integration, and track processing.