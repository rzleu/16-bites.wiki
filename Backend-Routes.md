# Backend Routes

## API endpoints

### HTML

- `GET / StaticPagesController#root`

### Session (Sign-in & Sign-out)

- `POST /api/session`
- `DELETE /api/session`

### Users (Sign-up & Search Users)

- `GET /api/users`
- `POST /api/users`
- `PATCH /api/users` - current user can update profile

### Likes (Like and Unlike a photo)

- `POST /api/likes`
- `DELETE /api/likes/:id`

### Follow (Follow and Unfollow a user)

- `POST /api/follows`
- `DELETE /api/follows/:id`

### Photos (upload and delete photos)

- `POST /api/photos`
- `DELETE /api/photos/:id`
- `GET /api/photos/:id/likes` - gets all likes for a photo

### Bonus

- I want to somehow generate dynamic photos based on a user's location so I'll probably want an api endpoint that accepts a user's location then performs a get request to the backend to fetch photos.
- `GET /api/location_photos`