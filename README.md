# ReactionRadar
Personal content discovery tool for finding viral video posts on Reddit, Twitch, and YouTube
# ReactionRadar

A personal content discovery tool that aggregates trending video posts from Reddit and YouTube into a local dashboard. Used for scouting viral content as inspiration for YouTube reaction commentary videos.

## Features

- Pulls hot posts from public subreddits via the Reddit API (PRAW)
- Pulls trending videos from the YouTube Data API
- Filters by upvotes, velocity, age, and subreddit
- Composite scoring system to surface the strongest candidates
- Local Flask dashboard at `localhost:5000`
- SQLite database for deduplication and persistence

## Status

In active development. Phase 1 in progress.

## Stack

- Python 3.10+
- Flask + SQLite
- HTMX + Tailwind (frontend)
- PRAW (Reddit API)
- google-api-python-client (YouTube)

## Setup

Coming soon.
