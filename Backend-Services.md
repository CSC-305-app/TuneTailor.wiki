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