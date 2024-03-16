# User Manual 

At its core, Yodel's goal is to connect music listeners across the fractured streaming landscape. Spotify, Apple Music, and YouTube users can come together and share playlists and songs!

## Development Environment Setup

Yodel uses both a frontend and backend. To run the frontend:
1. Create a `.env` file in the frontend folder. Add your firebase API key as follows:
```
VITE_FIREBASE_API_KEY=...
VITE_BACKEND_URL=...
```
2. To start the development server, navigate to the frontend folder and run:
```bash
npm run dev
```

To run the backend:
1. Create a `.env` file in the backend folder. Add your music API key as follows:
```
CLIENT_ID="..."
CLIENT_SECRET="..."
```
IMPORTANT: For security reasons, users must be added to the MusicAPI dashboard before they can authenticate in yodel.

To start the server, navigate to the backend folder and run 
```
node index.js
```

With both the frontend and the backend running, the app should function as expected. By default, you can visit it at localhost:5173 in your browser.

## Usage
Users must first create an account. You can do this by signing up. Emails and usernames must be unique and passwords must be at least 6 characters long. 

<img width="668" alt="Screenshot 2024-03-13 at 3 47 39 PM" src="https://github.com/yeehaw130/yodel/assets/40647794/a3ceb7e5-da73-43ef-991a-a37d68c85be9">

Once that's done, you should be able to see a feed of playlists (after it loads). To add your own, you need to connect your music streaming platform of choice. We currently support Spotify, Apple Music, and YouTube. Navigate to the profile page by clicking the profile widget (do not click the profile picture) and click "Connect to Music Service."

<img width="964" alt="Screenshot 2024-03-13 at 3 51 03 PM" src="https://github.com/yeehaw130/yodel/assets/40647794/c0877e25-6145-4955-ab71-cf3eb9477320">

This should redirect you to a page where you can choose your music platform of choice.
<img width="687" alt="Screenshot 2024-03-13 at 3 52 18 PM" src="https://github.com/yeehaw130/yodel/assets/40647794/b245edce-bf1a-4f78-857a-d53a29082a4f">

Once you log in to your account, you will be redirected back to Yodel. To upload a playlist, navigate back to your profile page and and click upload playlists. You can then select a playlist from your library to post to the yodel feed. You can navigate back to the home page by clicking your profile picture. Notice that the playlist you just uploaded is now in your library.

Some more functions:
- like playlists by double clicking on their cover art
- listen to music previews by clicking on the songs
- visit other user's profiles by clicking on their profile pictures in the feed
- follow users by clicking on the follow button in their profile (they should appear in the friends widget; you can also visit their profile by clicking on their name here)
- view all songs in uploaded playlists by clicking view songs on the profile page
- see a list of followers and following in the profile by clicking on the respective buttons