
# User Stories

## Users

### Sign UP

- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  - When I'm on the `/signup` page:
    - I would like to enter my email address and preferred password on a laid-out form to create an account.
    - I would like the website to log me in upon completing the sign-up form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the sign-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    - So that I can try again without needing to refill forms I entered valid data into.

### Log in

- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  - When I'm on the `/login` page:
    - I would like to be able to enter my email and password on a laid-out form.
    - I would like the website to log me in upon completing the log-in form.
      - So that I can seamlessly access the site's functionality
  - When I enter invalid data on the log-up form:
    - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      - So that I can try again without needing to refill forms I entered valid data into.

### Demo User

- As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  - When I'm on either the `/signup` or `/login` pages:
    - I can click on a Demo User button to log in and allow me access as a regular user.
      - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  - While on any page of the site:
    - I can log out of my account and be redirected to the landing page.
      - So that I can easily log out to keep my information secure.

## Game (Feature 1)

### Create a new Game

- As a logged in user, I want to be able to create a new business on GameHarmony.
  - When I'm on the `/games/new` page:
    - I would like to be able to enter my game title, price, developer, publisher, about game, description, and game image on a laid out form.
      - So that my game will show up when someone is looking for it.

### Viewing all Game

- As a logged in _or_ logged out user, I want to be able to view a selection of all the games in my DB.

  - When I'm on the `/games` page:
    - I can view a list of games from my DB.
      - So I can choose what games I am interested in playing.

- As a logged in _or_ logged out user, I want to be able to view a specific game and its associated information and reviews.
  - When I'm on the `/games/:id` page:
    - I can view the content of the specific game and the associated information (price, developer, image, etc) and reviews.
      - So that I can read and understand what sort of game it is.

### Updating Business

- As a logged-in user, I want to be able to edit my game by clicking an Edit button associated with the game in the user drop-down menu under manage games.
  - When I'm on the `/games/current` pages:
    - I can click "Edit" to permanently change my listed business.
      - So that I can fix any errors I make in my business info.

### Deleting Business

- As a logged-in user, I want to be able to delete my business by clicking a Delete button associated with the "manage business" anywhere that the business appears.
  - When I'm on the `/games/current` pages:
    - I can click "Delete" to permanently delete a game I have listed.
      - So when a game is no longer playable, the game owner can remove it.

## GameHarmony's Reviews

### Create a new review for a specific game

- As a logged-in user, I want to be able to create a new review on a specific game on GameHarmony.
  - When I'm on the `/games/:id` page:
    - I would like to be able to leave a review for that game regarding my feedback/opinions.
      - So that others may be able to see if this game is worth their time playing.

### Viewing all reviews on a specific business

- As a logged in _or_ logged out user, I want to be able to view a selection of all the reviews for a specific business.

  - When I'm on the `/games/:id` page:
    - I can view up to the 8 most recent reviews.
      - So that I can decide if I want to check out this game.

### Updating a review for a specific business

- As a logged in user that has left a review for a specific game, I want to be able to edit my review by clicking an Edit button associated with the business in the review section.
  - When I'm on the `/games/:id` pages:
    - I can click "Edit" to make permanent changes to the review I have posted.
      - So that I can fix/update any errors I make when I write the review.

### Deleting a review for a specific business

- As a logged in user that has left a review for a specific business, I want to be able to delete my review by clicking a Delete button associated with the review I left in the review section.
  - When I'm on the `/games/:id` pages:
    - I can click "Delete" button to permanently delete a review I have posted.
      - So when I feel the review is no longer relevant, I can remove it.