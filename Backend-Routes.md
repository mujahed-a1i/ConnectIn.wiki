# HTML
- GET / - FrontendIndex (StaticPagesController#FrontendIndex) - Static HTML page

# API Endpoints

## Users
- **GET /api/users/:id**
  - Retrieve details about a specific user using a GET request to the "/api/users/:id" endpoint.

- **POST /api/users**
  - Add a new user to the database after registration through a POST request to the "/api/users" endpoint.

- **PATCH /api/users**
  - Modify user information via a PATCH request to the "/api/users" endpoint.

- **DELETE /api/users**
  - Delete a user account; note that the demo user is exempt but a new user can be deleted.

## SessionController
- **GET /api/session**
  - Restore a user's session by sending a GET request to the "/api/session" endpoint.

- **POST /api/session**
  - Sign in a user using a POST request to the "/api/session" endpoint.

- **DELETE /api/session**
  - Sign out a user by sending a DELETE request to the "/api/session" endpoint.

## Profiles
- **GET /api/profiles/:id**
  - Retrieve information about a user's profile by sending a GET request to the "/api/profiles/:id" endpoint.

- **PATCH /api/profiles/:id**
  - Update a user's profile information through a PATCH request to the "/api/profiles/:id" endpoint.

## Connections
- **GET /api/connections**
  - Retrieve a user's connections using a GET request to the "/api/connections" endpoint.

- **POST /api/connections**
  - Create a connection request by sending a POST request to the "/api/connections" endpoint.

- **DELETE /api/connections/:id**
  - Remove or reject a connection by using a DELETE request to the "/api/connections/:id" endpoint.

## Experiences
- **GET /api/experiences**
  - Fetch experiences for the current profile page, applying filters as needed, through a GET request to the "/api/experiences" endpoint.

- **POST /api/experiences**
  - Add a user experience to the current profile page with a POST request to the "/api/experiences" endpoint.

- **PATCH /api/experiences/:id**
  - Update a user's experience on the current profile page via a PATCH request to the "/api/experiences/:id" endpoint.

- **DELETE /api/experiences/:id**
  - Delete a user's experience on the current profile page using a DELETE request to the "/api/experiences/:id" endpoint.

## Education
- **GET /api/education**
  - Retrieve education details for the current profile page, applying filters as necessary, through a GET request to the "/api/education" endpoint.

- **POST /api/education**
  - Add user education to the current profile page using a POST request to the "/api/education" endpoint.

- **PATCH /api/education/:id**
  - Update user education on the current profile page with a PATCH request to the "/api/education/:id" endpoint.

- **DELETE /api/education/:id**
  - Delete user education on the current profile page using a DELETE request to the "/api/education/:id" endpoint.

## Posts
- **GET /api/posts**
  - Fetch relevant posts, such as the user's feed or activity, using a GET request to the "/api/posts" endpoint.

- **GET /api/posts/:id**
  - Retrieve post information, rendering as a modal if the post has an image, with a GET request to the "/api/posts/:id" endpoint.

- **POST /api/posts**
  - Add a post created by the user through a POST request to the "/api/posts" endpoint.

- **PATCH /api/posts/:id**
  - Edit a post using a PATCH request to the "/api/posts/:id" endpoint.

- **DELETE /api/posts/:id**
  - Delete a post with a DELETE request to the "/api/posts/:id" endpoint.

## Likes
- **POST /api/likes**
  - Add a like to a post or comment using a POST request to the "/api/likes" endpoint.

- **DELETE /api/likes/:id**
  - Remove a like from a post or comment with a DELETE request to the "/api/likes/:id" endpoint.