# HTML
* GET / StaticPagesController#root
# API Endpoints

## Session
* `POST /api/session/` - login
* `DELETE /api/session/` - logout

## Users
* `POST api/users` - sign up

## Videos
* `GET api/videos` - display all videos returned from search result
* `GET api/videos/:id` - displays specific video

## Genres
* `GET /api/genres` - returns all genres and associated videos

## myList
* `GET /api/myList/:user_id` - returns all videos in users list
* `POST /api/myList/:user_id` - adds video to users list
* `DELETE /api/myList/:user_id` - deletes video in users list

## Previous_views
* `GET /api/previous_views` - returns all previously viewed videos for a user

## Shows
* `GET /api/shows` - returns all seasons in a show

## Seasons
* `GET /api/seasons` - returns associated videos in a season

