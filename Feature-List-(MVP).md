## 1. New account creation, log in, log out
* Users can create an account
* Users can log in and log out
* Make certain features only usable to logged in users
* Logged in users are redirected to their dashboard
* Logged out users are redirected to home page

## 2. Study Groups
* Users can add (CREATE) study groups
* Users can see (READ) a list of the study groups they belong to
* Users can edit (UPDATE) a study group they've created
* Users can remove (DELETE) a study group they've created
* Users can join different study groups

## 3. Rooms
* Users can add (CREATE) rooms in a study group they belong to
* Users can see (READ) all of rooms in a study group
* Users can edit (UPDATE) rooms that they've created
* Users can remove (DELETE) rooms they've created

## 4. Chat
* Users can add (CREATE) messages that will be sent to all users inside the same room
* Users can see (READ) messages in live time within rooms sent by other users in the room

## 5. Notes
* Users can add (CREATE) notes within a study group they're a part of
* Users can see (READ) all notes that have been posted to a study group they're a part of
* Users can edit/contribute to (UPDATE) all notes that have been posted to a study group they're a part of (does not have to be note owner)
* Users can delete (DELETE) notes that they own

# Bonus

## 6. Events (Google Calendar API)
* Users can CREATE events for a study group
* Users can see (READ) all events for a study group
* Users can add themselves to the attending list on the event (UPDATE) or take themselves off of the attending list
* Users can edit (UPDATE) the event
* Users can DELETE appointments they've created
* Google Calendar API - User can add events to their Google Calendar through OAuth

## 7. Albums
* Users can add (CREATE) albums within a study group they're a part of
* Users can see (READ) all albums have been created in a study group
* Users can edit (UPDATE) the title of any album they've created (or the title of any album within a group they own)
* Users can delete (DELETE) any album they've created (or any album within a group they own)

## 8. Images
* Users can add (CREATE) images within an album in a study group they're a part of
* Users can see (READ) all images that have been posted to a study group they're a part of
* Users can delete (DELETE) images that they own (or any images within an album they own, or any images within a group they own)

## 9. Collaborative Whiteboard / Leetcode Problems API
* Users in the same study group can interact on a collaborative whiteboard
* Users can receive a random leetcode problem to work on with another user