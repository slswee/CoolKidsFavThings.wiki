# Tech we want to use
- Scala 3
- ZIO
- ZIO HTTP
- DB: ???
- Front End: React or Scala JS / React?
  - Other considerations: Vue.js and Svelte

# MVP
- A User should be able to sign up / in with their own account
  - A User should be able to create an account with an email address/ username and password
  - A User should be able to sign in with an existing username/pw
  - A User should be denied access if they don't have an account
  - A User should be offered to create an account if their sign in is unsuccessful

- A User should be able to upload an image and description
  - A User should navigate to their gallery page and create an ... item?
  - A User must upload at least one image and a description
    - A user can upload multiple images at a time.
    - Images must be less than 5MB
  - A User must be authenticated in order to upload things to their gallery

- A User should be able to view a gallery of their stuff
  - A User must be authenticated in order to view their gallery
  - A User should be able to delete things from their gallery

- A User should be able to view other user's stuff
  - Only authenticated users can view other users stuff (for now)