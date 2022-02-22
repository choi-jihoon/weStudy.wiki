# API Routes
This web app uses the following API routes.

## Authentication
* `GET /api/auth/`
* `POST /api/auth/login`
* `GET /api/auth/logout`
* `POST /api/auth/signup`
* `GET /api/auth/unauthorized`

## Users
* `PUT /api/users/:userId`

## Groups
* `GET /api/groups/`
* `GET /api/groups/:groupId`
* `POST /api/groups/`
* `PUT /api/groups/:groupId`
* `DELETE /api/groups/:groupId`
* `PATCH /api/groups/:groupId/add`
* `PATCH /api/groups/:groupId`
* `PATCH /api/groups/:groupId/leave`
* `PATCH /api/groups/:groupId/remove/:userId`
* `GET /api/groups/:groupId/rooms`
* `GET /api/groups/:groupId/notes`
* `GET /api/groups/:groupId/events`
* `GET /api/groups/:groupId/albums`

## Rooms
* `GET /api/rooms/:roomId`
* `POST /api/rooms/`
* `PATCH /api/rooms/:roomId`
* `DELETE /api/rooms/:roomId`
* `GET /api/rooms/:roomId/chats`

## Chats
* `POST /api/chats/`

## Notes
* `GET /api/notes/:noteId`
* `POST /api/notes/`
* `PATCH /api/notes/:noteId`
* `DELETE /api/notes/:noteId`

## Albums
* `GET /api/albums/:albumId`
* `POST /api/albums/`
* `PUT /api/albums/:albumId`
* `DELETE /api/albums/:albumId`
* `GET /api/albums/:albumId/images`

## Images
* `POST /api/images/`
* `DELETE `/api/images/:imageId`