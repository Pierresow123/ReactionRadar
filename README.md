# ReactionRadar

A local desktop application for personal content discovery on Reddit.

## Overview

ReactionRadar is a single-user, personal-use Python application that runs locally on the user's computer. It performs read-only retrieval of publicly available posts from a configured list of public subreddits, displays them in a local web dashboard, and helps the user identify viral content for their own video production purposes.

The application does not post, comment, vote, message, or interact with Reddit users in any way. All operations are read-only against publicly accessible content.

## Architecture

- **Language:** Python 3.11+
- **Reddit API access:** Official PRAW library
- **Web framework:** Flask (local server, localhost:5000)
- **Database:** SQLite (local file)
- **Frontend:** HTMX + Tailwind CSS

## Operations performed

The application performs the following operations against the Reddit Data API:

1. OAuth authentication using a registered "script"-type application
2. Read-only fetching of `hot` listings from public subreddits using PRAW's standard methods
3. Storage of public post metadata in a local SQLite database
4. Optional fetching of top comments to count laugh-keyword frequency for content scoring
5. Display of aggregated data in a local web dashboard

## What this application explicitly does NOT do

- It does NOT post submissions or comments
- It does NOT vote on posts or comments
- It does NOT send messages to users
- It does NOT follow or unfollow accounts
- It does NOT modify any Reddit content
- It does NOT scrape user profiles
- It does NOT access private messages or non-public subreddits
- It does NOT redistribute, sell, or share Reddit data with any third party
- It does NOT use Reddit data to train AI/ML models
- It does NOT run on a public server — it runs only on the user's local machine

## Volume and rate

The application is intended for occasional personal use, with an estimated volume of 200-500 read requests per day during active use, well below standard rate limits. Fetches are user-triggered, not scheduled or continuous.

## Compliance

This application is intended to comply fully with Reddit's Data API Terms and Responsible Builder Policy. It is read-only, single-user, non-commercial, and operates within the scope of legitimate personal use cases for the Reddit Data API.

## Status

In active development. Initial Phase 1 build in progress.
