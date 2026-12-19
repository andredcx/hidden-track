# Hidden Track: setup (about 15 minutes, once)

Needs: Spotify Premium, a GitHub account (free), a computer for steps 1-2.

1. Host the files (GitHub Pages)
   - github.com > New repository > name `hidden-track` > Public > Create.
   - "uploading an existing file" > drag in index.html, manifest.webmanifest and the three icon PNGs > Commit.
   - Settings > Pages > Source: "Deploy from a branch", Branch: main, folder / (root) > Save.
   - After 1-2 minutes your app is at https://YOUR-GITHUB-NAME.github.io/hidden-track/

2. Create the Spotify app
   - developer.spotify.com/dashboard > log in with your Premium account > Create app.
   - Name/description: anything. Redirect URI: https://YOUR-GITHUB-NAME.github.io/hidden-track/
     (exactly, including the final slash). API: tick "Web API". Save.
   - Open the app's Settings and copy the Client ID.
   - Anyone else who logs in with their own Spotify account must be added under
     User Management (max 5 people). Not needed if only you log in.

3. On the iPhone
   - Open the URL from step 1 in Safari > Share > Add to Home Screen.
   - Open Hidden Track from the Home Screen, paste the Client ID, Save, Log in with Spotify.
   - Allow camera access when asked.

Playing
   - Open the Spotify app once and play any song for a second (this "wakes" it as a
     playback device), then switch to Hidden Track and scan cards.
   - QR codes must contain open.spotify.com/track/... links (or spotify:track:... URIs).
