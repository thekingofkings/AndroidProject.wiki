# Where to add the user generated data into local database


## The Local DB tables

There are **8** tables in total in the client-side local DB. When the Internet connection to server is not available, user generated data is stored in the local DB first. At a later time, when the Internet connection is restored, we synchronize the local DB with server.

The **8** tables are 
- activities
- activity_tracks
- sleep_disturbances
- sleep_rituals
- sleep_track_disturbances
- sleep_track_rituals
- sleep_tracks
- users


