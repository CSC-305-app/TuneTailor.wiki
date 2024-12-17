**Purpose**

The API documentation provides details of all Web APIs and cloud functions used by TuneTailor. It includes endpoints, request and response formats, authentication methods, and usage descriptions.

***

API Endpoints

1. https://sendemailtouser-ww3afd5vfq-uc.a.run.app
* Purpose: Sends a welcome email to new users via a custom cloud function.
2. https://accounts.spotify.com/api/token
* Purpose: Retrieves Spotify access tokens for API requests.
3. https://api.spotify.com/v1/search
* Purpose: Searches for tracks, albums, or artists in Spotify.
4. https://api.spotify.com/v1/artists/[id]
* Purpose: Retrieves details of a specific artist using the artist’s Spotify ID.
5. https://accounts.spotify.com/authorize?client_id=7f50af207dce4ca4939794d677bd4316&response_type=code&redirect_uri=https://tune-tailor-z08x0g.flutterflow.app/
* Purpose: Initiates Spotify’s OAuth2 authorization flow to authenticate users.
6. https://api.spotify.com/v1/search[customURL]
* Purpose: Allows advanced or parameterized searches on Spotify.
7. https://api.spotify.com/v1/me
* Purpose: Fetches the current user’s Spotify profile information.
8. https://api.spotify.com/v1/playlists/[playlist_id]/tracks
* Purpose: Retrieves tracks from a specific Spotify playlist using its ID.
9. https://api.spotify.com/v1/artists/[artist_id]/top-tracks
* Purpose: Fetches the top tracks of a specific artist.
10. https://api.spotify.com/v1/me/playlists
* Purpose: Retrieves all playlists belonging to the authenticated Spotify user.
11. https://refreshspotifytoken-ww3afd5vfq-uc.a.run.app
* Purpose: Custom cloud function to refresh an expired Spotify access token.
12. https://processtracks-ww3afd5vfq-uc.a.run.app
* Purpose: Processes and analyzes tracks within a playlist using a custom cloud function.
13. https://api.spotify.com/v1/playlists/[id]
* Purpose: Fetches the metadata and details of a specific playlist.

***

**Request and Response Formats**

1. Send Welcome Email

* Endpoint: https://sendemailtouser-ww3afd5vfq-uc.a.run.app
* Method: POST
* Request Body:
```
{
  "to": "user@example.com",
  "subject": "Welcome",
  "body": "Welcome to TuneTailor!"
}
```
Response:
```
{
  "status": "success",
  "message": "Email sent successfully"
}
```

***

2. Retrieve Spotify Access Token

* Endpoint: https://accounts.spotify.com/api/token
* Method: POST
* Request Headers:
```
Content-Type: application/x-www-form-urlencoded  
Authorization: Basic <Base64(client_id:client_secret)>
```
* Request Body:
```
{
  "grant_type": "authorization_code",
  "code": "<auth_code>",
  "redirect_uri": "https://tune-tailor-z08x0g.flutterflow.app/"
}
```
Response:
```
{
  "access_token": "BQD12345abcd",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "AQD98765zyx",
  "scope": "user-read-private user-read-email"
}
```

***

3. Spotify Search Endpoint

* Endpoint: https://api.spotify.com/v1/search
* Method: GET
* Request Parameters:
```
q=<search_query>
type=<artist|track|album>
limit=<number>
```
Headers:
```
Authorization: Bearer <access_token>
```
Response:
```
{
  "tracks": {
    "items": [
      {
        "id": "123trackID",
        "name": "Song Title",
        "artists": [
          {
            "id": "artistID",
            "name": "Artist Name"
          }
        ],
        "album": {
          "id": "albumID",
          "name": "Album Title"
        }
      }
    ]
  }
}
```

***

