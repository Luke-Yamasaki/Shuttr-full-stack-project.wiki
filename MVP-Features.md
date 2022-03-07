# User actions
### Visiting user
> * Visiting users (not a demo user) will be redirected to the welcome page.
> * Visiting users can search for images, people and tags from the welcome page.
> * Visiting users cannot upload images or comment on images. 

### Regular user
> * Users can sign up, log in, edit their info and log out.
> * Logged in users are redirected to their feed.
> * Logged in users can upload images, create tags and comment on images.
> * Logged out users will be redirected to the login page.

### Demo user
> * Anyone can click the Demo user button and get logged in as a demo user.
> * Demo users will be redirected to the demo user's feed.
> * Demo users can upload images, create tags and comment on images.
> * Logged out Demo users will be redirected to the signup page.

# Images
### Create
> * Click on the cloud upload icon and get redirected to the image form page.
> * The user will see remaining photo count out of 100 and a drag and drop field with a file select option as well.
> * Select a file and a grey block appears with a left sidebar and a preview card.
> * Edit the title, description, add tags, and change privacy settings.
> * The preview card also has an optional `Add a description` input. 
> * When the user is ready, they can click the blue Upload Photo button under the navbar in the right corner of the screen.
> * A modal with a confirmation message will appear. Select Upload or Continue Editing.
> * Get redirected to the `/users/:userId` profile page.

### Read
> * Find images based on userId, imageId, and tags.
> * Images will appear in card components that have uploader profile pictures and info. 
> * If you uploaded the image, the user name in the image card will say `by YOU!`.
> * Individual photos have a footer with uploader info, comments count and the date the image was photographed or exported from software. 
> * If the user scrolls down, you will see comments, tags and additional info about privacy, usage rights and safety. 

### Update
> * If you uploaded the image, you will see an edit icon in the bottom right of the image preview field.
> * Clicking the edit icon opens a `<ul>` list with the options: `Editor`, `Rotate`, `Replace`, and `Delete`. 
> * Crop and scale the image in Editor.

### Delete
> * 

# Comments
### Create
### Read
### Update
### Delete

# Tags
### Create
### Read
### Delete

# Search

