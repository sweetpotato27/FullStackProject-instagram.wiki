## HTML
* `GET /` StaticPagesController#root
## API Endpoints
### __`users`__
* `POST /api/users` - user sign up
### __`session`__
* `POST /api/session` - login
### __`posts`__
* `GET api/posts` - returns filtered posts
* `GET api/posts/:id` - returns specific post
* `POST api/posts` - persists new post to back-end database
* `PATCH api/posts/:id` - updates a post and persists new data to back-end database
* `DELETE api/posts/:id` - removes a post from the back-end database
### __`comments`__
* `POST api/posts` - persists new comment to back-end database
* `PATCH api/posts/:id` - updates a comment and persists new data to back-end database
* `DELETE api/posts/:id` - removes a comment from the back-end database

#### [Home](https://github.com/BabyDylPo/FullStackProject-instagram/wiki)
#### [Schema](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Schema)
#### [Sample State](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Sample-State)
#### [MVP List](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/MVP-List)
#### [Front End Routes](https://github.com/BabyDylPo/FullStackProject-instagram/wiki/Front-End-Routes)