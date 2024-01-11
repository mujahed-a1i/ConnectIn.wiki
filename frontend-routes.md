# Frontend Routes

## Logged Out Routes:
- `/` 
  - `Component`
    - SplashPage
- `/login` 
  - `Components`
    - SessionForm - Form for logging in a user
- `/signup`
  - `Components`
    - SessionSignUpForm - Form for creating a user's account login

## Logged In Routes:
- `/feed`
  - `Components`
    - FeedIndex - Index of posts of Users you are connected with and company/person a user follows

- `/profile/:id` 
  - `Components`
    - ProfilePage - Contains user's profile show page including experience, education and activity 
    feed.

- `/profile/:id/experiences` 
  - `Components`
    - ExperienceIndex - User's Experiences Index Page

- `/profile/:id/connections`
  - `Components`
    - ConnectionsIndex - Connections and Connections Request Index Page

- `/profile/:id/posts` 
  - `Components` 
    - PostIndexPage - User's Post Index Page

- `/profile/:id/:postId` 
  - `Components`
    - PostIndexItem - User's Post Show Page
  
- `/profile/:id/:postid/:commentid
