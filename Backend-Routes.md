# Backend Routes

## HTML

- `GET / StaticPagesController#root`

## API endpoints

### Session (Sign-in & Sign-out)

- `POST /api/session`  log in, return current user params
- `DELETE /api/session` log out, destroy from local storage

### Users (Sign-up & Search Users)

- `GET /api/users/:id` return a user, follows and photos
- `POST /api/users`  create new user, redirect to user page, return user params
- `PATCH /api/users` - current user can update profile\
- `DELETE /api/users/:id` delete logged in user, redirect to root

### Likes (Like and Unlike a photo)

- `POST /api/photo/:id/like` create like
- `DELETE /api/photo/:id/like` delete like

### Follow (Follow and Unfollow a user)

- `POST /api/follows` create a follow
- `DELETE /api/follows/:id` delete a follow

### Photos (upload and delete photos)

- `POST /api/photos` create photo
- `POST /api/photos/:id` edit photo 
- `DELETE /api/photos/:id` delete photo
- `GET /api/photos/:id/likes` - get all likes for a photo 

### Bonus

- I want to somehow generate dynamic photos based on a user's location so I'll probably want an api endpoint that accepts a user's location then performs a get request to the backend to fetch photos.
- `GET /api/location_photos`