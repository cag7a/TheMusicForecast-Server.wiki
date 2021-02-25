## Getting Playlists
MVP: Get the featured playlists, collect their tracks, get the attributes for each playlist, store in db
ORP: On a weekly schedule, gather attributes about the newest featured playlists and update db

Steps:
- Get featured playlists (https://developer.spotify.com/console/get-featured-playlists/)
- Get tracks from each (https://developer.spotify.com/console/get-playlist-tracks/)
- Get attributes about each track (https://developer.spotify.com/console/get-audio-features-several-tracks/)
- Assemble to describe playlist
- Store in db