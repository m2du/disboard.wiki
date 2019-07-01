# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` -log out

### `users`
- `GET /api/users` - returns the user information of all users in servers with the current user
- `POST /api/users` - sign up

### `servers`
- `GET /api/servers` - returns the server information of all servers the current user has joined
- `POST /api/servers` - creates a new server owned by the current user

### `channels`
- `GET /api/:server_id/channels` - returns the channel information of all channels in the server
- `POST /api/:server_id/channels` - creates a new channel in the server
- `GET /api/channels` - returns the channel information of all DMs of the current user
- `POST /api/channels/:userId` - creates a new DM channel between current user and another user 

### `messages`
- `GET /api/:channel_id/messages` - returns the message information of all messages in the channel
- `POST /api/:channel_id/messages` - creates a new message in the channel
- `PATCH /api/messages/:id` - edits a message
- `DELETE /api/messages/:id` - removes a message