# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `users`
- `GET /api/users` - returns the information of all users in servers with the current user
- `POST /api/users` - sign up

### `guilds`
- `GET /api/users/:user_id/guilds` - returns the information of all guilds the current user has joined
- `POST /api/users/:user_id/guilds` - creates a new guild owned by the current user
- `GET /api/users/:user_id/guilds/:id` - returns information of a specific guild the user has joined
- `PATCH /api/users/:user_id/guilds/:id` - edits information of a specific guild if the user is the owner
- `DELETE /api/users/:user_id/guilds/:id` - deletes the guild if the user is the owner

### `channels`
- `GET /api/channels` - returns the channel information of all DMs of the current user
- `GET /api/:server_id/channels` - returns the information of all channels in the server
- `POST /api/channels/:userId` - creates a new DM channel
- `POST /api/:server_id/channels` - creates a new channel in the server

### `messages`
- `GET /api/:channel_id/messages` - returns the information of all messages in the channel
- `POST /api/:channel_id/messages` - creates a new message in the channel
- `PATCH /api/messages/:id` - edits a message
- `DELETE /api/messages/:id` - removes a message