# Hidden Track: one app for iPhone and laptop

Needs: Spotify Premium, a free GitHub account, a computer for the one-time setup.

1. GitHub: new PUBLIC repository "hidden-track" > upload all files from this folder >
   Settings > Pages > Deploy from a branch > main, / (root) > Save.
   Address: https://YOUR-GITHUB-NAME.github.io/hidden-track/
2. developer.spotify.com/dashboard > Create app (or open your existing one) >
   Redirect URIs: add https://YOUR-GITHUB-NAME.github.io/hidden-track/ (exactly, final slash included) > Save.
   Copy the Client ID.
3. iPhone: open the address in Safari > Share > Add to Home Screen > open the icon >
   paste Client ID > Log in with Spotify.
   Laptop (optional): open the same address in Chrome/Edge/Safari > paste Client ID > Log in.
4. Paste a playlist link (Spotify: playlist > ... > Share > Copy link) > Load playlist.
5. Before playing: open Spotify on the device that should play and play any song for a second.
   Then: Play > Reveal > Next song. The Deck tab shows the decade chart.

## YouTube playlists

Paste a YouTube or YouTube Music playlist link (public or unlisted) the same way as a Spotify one.
The videos play in the page itself, so these playlists don't need Spotify: choose "Continue without Spotify" at setup.
The player is hidden until you reveal the song. Songs count under their video's upload year until they are played; then the real year
is looked up on Genius (add a free access token under Settings) and on Spotify if you're logged in,
or on MusicBrainz if neither knows the song. Upload years are marked with "?".
Videos that can't be played outside YouTube are left out.

The first time, the app asks for a free YouTube Data API v3 key and shows how to get one.
The key is stored only in your browser (Settings > YouTube API key).

## Run it on your own computer

In this folder, run:

    python -m http.server 8765 --bind 127.0.0.1

Open http://127.0.0.1:8765/ and add exactly that address to the Redirect URIs of your Spotify app.
Use 127.0.0.1, not localhost: Spotify doesn't accept localhost.

To avoid entering your keys in every browser, copy `.env.example` to `.env` and fill it in. The app reads it at startup.
If the keys are already in the app, Settings > "Copy keys for .env" copies them for pasting.
Git ignores `.env`. Keep it on your own computer: anything that can open this local address can read it.
