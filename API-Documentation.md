Shuttr employs the following backend API routes to listen to the React/Redux frontend requests. 

## Session 
The session route handles restoring the session user, logging in, and logging out.
* POST  `/api/session`
* GET   `/api/session`
* DELETE  `/api/session`

## Users
The users route handles signing up, retrieving all users, searching for users, editing user info, and deleting a user.
* POST  `/api/users`
* GET   `/api/users`
* GET   `/api/users/:userId`
* PUT `/api/users/:userId`
* DELETE  `/api/users/:userId`

## Images
The images route handles uploading an image, retrieving all images, searching for images, editing images, and deleting images.
* POST  `/api/images`
* GET   `/api/images`
* GET   `/api/images/:imageId`
* PUT `/api/images/:imageId`
* DELETE  `/api/images/:imageId`

## Comments

## Tags

## ImageTag