# Syncing Games between Itchio and Playdate

## Overview
This application allows users to sync their games from Itchio to the Playdate device. The process involves logging in to both Playdate and Itchio, viewing available games, and managing the syncing process.

## 1. Logging in to Playdate
### Screen: Login Screen
- **Functionality**: Users enter their Playdate credentials.
- **Navigation**: Upon successful login, the app navigates to the Itchio OAuth login screen.

## 2. OAuth Login for Itchio
### Screen: OAuth Login Screen
- **Functionality**:
  - A primary button leads to the Itchio app authentication page via a web browser.
  - Post-authentication, users return to the app and input the received token.
- **Navigation**: Correct token input leads to the app home screen.

## 3. Home Screen and Game Lists
### Screen: Home Screen
- **Lists Displayed**:
  - **Itchio Games**: Filtered by the Playdate tag.
  - **User Games**: Owned Itchio games tagged for Playdate.
  - **Favourite Games**: User-selected favourites from their games.
- **Functionality**: Users can view and manage their game lists.

## 4. Updating Game Lists
### Feature: 'Update All' button in the header bar
- **Functionality**: Initiates downloading games from Itchio and syncing them with the Playdate sideloading SDK.

## 5. Additional Information
- **Performance and Design**: The app is designed for efficiency and user-friendliness, adhering to best practices in coding and design.
- **Feedback and Support**: Details on how users can report issues or seek help.

## Navigational Flowchart
[Insert navigational flowchart image here]

## Screenshots and Descriptions
<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/0b46446e-ed93-4671-9573-b35e7993e16d"
         alt="Login Playdate" style="width: 100%;">
    <figcaption>Login Screen for Playdate Credentials</figcaption>
</figure>
<br>

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/2190fefa-1a21-46ae-a6bc-d44c9f1e5649"
         alt="Login Itchio" style="width: 100%;">
    <figcaption>Login Screen for Itchio Credentials</figcaption>
</figure>
<br>

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/e8bcfad4-8418-4f39-b604-08755712efe9"
         alt="Login Itchio – Awaiting Token" style="width: 100%;">
    <figcaption>Login Itchio – Awaiting Token Input</figcaption>
</figure>
<br>

<figure style="width: 25%;">
    <img src="https://github.com/omniboyOK/playdate-itchio-sync-client/assets/16128709/1fdba15e-f5c4-400b-9996-ebb13fe2f9a9"
         alt="My Games" style="width: 100%;">
    <figcaption>My Games Screen</figcaption>
</figure>
