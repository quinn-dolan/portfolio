# Spotify Listening Habits: EDA & Dashboard
 
A Looker Studio dashboard built from a year of my own Spotify streaming history. It shows what I actually listen to, when I listen, and which songs I skip.
 
**[View the dashboard →](https://drive.google.com/file/d/1BpKccC3qK1_FTypWOSV0JM7mKZf6aZr7/view?usp=sharing)**
 
![Spotify EDA Screenshot](spotify-eda-screenshot.png)
 
## What's in it
 
**Overview.** Total minutes and tracks played over the last 365 days, broken down by day of week and hour of day (Central time). This is where daily patterns show up, like morning listening, the commute, and winding down at night.
 
**Artist deep dive.** Pick any artist to see minutes played by month, top tracks, and day-of-week patterns. It makes it easy to tell whether an artist is a steady habit or a short binge after a new release.
 
**Month deep dive.** The same view, organized by month instead of artist: top tracks and artists for any month, plus each artist's share of that month's listening.
 
**Skip behavior.** Plays grouped by how long I listened (under 5, 15, 30, and 90 seconds, or 90+ seconds) for each artist. This separates the songs I sit through from the ones I skip.
 
## How it's built
 
I started with Spotify's Extended Streaming History export and cleaned and reshaped it for Looker Studio. Parameter controls drive the artist and month views, so you can explore the data instead of looking at a fixed set of charts.
 
## Tools
 
Looker Studio.
