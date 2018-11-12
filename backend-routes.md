# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - returns the user information of displayed decks
* `POST /api/user` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `decks`
* `GET /api/decks` - returns relevant decks (filtered by data/params) and for the Deck Search feature
* `GET /api/decks/:id` - returns deck
* `POST /api/decks` - creates a deck
* `PATCH /api/decks/:id` - edit a deck
* `DELETE /api/decks/:id` - remove a deck
### `tags`
* `POST /api/decks/:deck_id/tags` - tag a deck
* `DELETE /api/decks/:deck_id/tags` - untag a deck
