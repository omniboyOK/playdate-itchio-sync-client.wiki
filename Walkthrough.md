# Syncing Games between Itchio and Playdate

## Overview
This application allows users to sync their games from Itchio to the Playdate device. The process involves logging in to both Playdate and Itchio, viewing available games, and managing the syncing process.

## 1. OAuth Login for Itchio
### Screen: OAuth Login Screen
- **Functionality**:
  - A primary button leads to the Itchio app authentication page via a web browser.
  - Post-authentication, users return to the app and input the received token.
- **Navigation**: Correct token input leads to the app home screen.

## 2. Home Screen and Game Lists
### Screen: Home Screen
- **Lists Displayed**:
  - **Itchio Games**: Filtered by the Playdate tag.
  - **User Games**: Owned Itchio games tagged for Playdate.
  - **Favourite Games**: User-selected favourites from their games.
- **Functionality**: Users can view and manage their game lists.

## Screenshots and Descriptions

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/0bb5aa16-3a2a-4fb4-b649-ff59d477c64c"
         alt="Login Itchio" style="width: 100%;">
    <figcaption>Login Screen for Itchio Credentials</figcaption>
</figure>
<br>

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/b16626d0-cb57-4ca4-97b4-cee6d6d96d85"
         alt="Login Itchio – Awaiting Token" style="width: 100%;">
    <figcaption>Login Itchio – Awaiting Token Input</figcaption>
</figure>
<br>

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/d0b5e07a-6eb1-49d1-a13c-5e2236cdf68f"
         alt="Home" style="width: 100%;">
    <figcaption>Home Screen</figcaption>
</figure>
<br>

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/fcc95bae-2f8a-4d48-bdec-9122a417f0df"
         alt="My Games" style="width: 100%;">
    <figcaption>My Games Screen</figcaption>
</figure>
<br>