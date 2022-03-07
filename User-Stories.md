# User Actions

## Visiting
> ## As a visiting, non-demo user:
>> * I want to be able to explore Shuttr without having to create an account.
>> * I want to search for images, users or tags.
>> * I want to see image info and comments.

## Demo 
> ## As a demo user:
>> * I want to skip authentication at the click of a button.
>> * I expect to find a demo user button in both the log in and sign up forms.
>> * I want to do everything a normal user can do.
>> * I do not expect to be able to change demo-user account settings.

## Sign Up
> ## As a new user:
>> * I want to sign up for Shuttr via a sign-up form.
>>> ### When I'm on the `/signup` page:
>>>> * I would like to just enter my email, password and confirmed password on a clearly laid out form.
>>>> * I do not like captchas.
>>>> * I do not like to enter my birthday info, but I understand the need for safe search.
>>>> * I expect to be redirected to a newsfeed or dashboard upon successful sign up.
>>> ###  When I enter invalid data on the sign-up form:
>>>> * I would like the website to display errors and keep all input except for the password and confirmed password.
>>>> * I want to see why my input failed and I do not want to enter in information again. 

## Log in
> ## As a logged out user: 
>> * I want to be able to log in to the website via a log-in form.
>>> ### When I'm on the `/login` page:
>>>> * I would like to enter my email and password on a clearly laid out form.
>>>> * After logging in, I want to be redirected to my newsfeed.
>>> ### When I enter invalid data on the log-in form:
>>>> * I would like the website to display errors and keep all input except for the password and confirmed password.
>>>> * I want to see why my input failed and I do not want to enter in information again. 

## Log Out
> ## As a logged in user: 
>> * I want to log out by clicking `Log out` or `Sign out` in the user icon dropdown menu within the navigation bar. 
>>> ### While on any page of the site:
>>>> * I expect to find a log out option in the user icon dropdown menu within the navigation bar.
>>>> * I expect to be redirected to the `/welcome` or `/login` page.

# Images

## Upload image
> ## As a logged in user:
>> * I want to upload an image(s).
>>> ###  When I click the upload cloud icon in the nav bar:
>>>> * I expect to be redirected to the `/upload` page.
>>> * When I'm on the `/upload` page:
>>>> * I expect to be able to drag and drop or select an image(s) from from computer or phone. 
>>>> * I expect to preview my image, crop or rotate it and edit the title, description and tag info. 

## Viewing images
> ## As a logged in _or_ logged out user, I want to explore and search for images.
>> ### When I'm on the `/images` page:
>>> * I expect to view the most recently posted images.
>>> * I expect to also filter through images by tags and users.
>> ### When I search for an image in the navbar:
>>> * I expect to see a list of images that match the criteria.
>> ### When I search for a specific image in the browser's navigation bar:
>>> * I expect to be redirected to the specific image's page at `/images/:imageId`.
* As a logged in _or_ logged out user, I want to be able to view a specific question and its associated answers and comments.
  * When I'm on the `/questions/:id` page:
    * I can view the content of the question, as well as the associated answers and comments.
      * So that I can read answers and comments

### Updating Questions

* As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the question anywhere that my question appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors I make in my questions.

### Deleting Questions

* As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the question anywhere that my question appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete a question I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Comments

### Answer Questions

* As a logged in user, I want to be able to comment on answers.
  * When I'm on the homepage, I want to click the title of the question in my feed so that I am redirected to the /questions/:id page
    * When I'm on the `/questions` or `/questions/:id` page:
      * I can write and submit a new answer.

### Viewing Answers

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent answers.
  * When I'm on the `/questions` page:
    * I can view the ten most recently posted questions.
      * So that I can see what my peers are asking. 

* As a logged in _or_ logged out user, I want to be able to view a specific question and its associated answers and comments.
  * When I'm on the `/questions/:id` page:
    * I can view the content of the question, as well as the associated answers and comments.
      * So that I can read answers and comments

### Updating Answers

* As a logged in user, I want to be able to edit my answers by clicking an Edit button associated with the answer anywhere that my answer appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors I make in my questions.

### Deleting Answers

* As a logged in user, I want to be able to delete my answers by clicking a Delete button associated with the answer anywhere that my answer appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete an answer I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily remove it.

## Answers

### Answer Questions

* As a logged in user, I want to be able to answer questions.
  * When I'm on the homepage, I want to click the title of the question in my feed so that I am redirected to the /questions/:id page
    * When I'm on the `/questions` or `/questions/:id` page:
      * I can write and submit a new answer.

### Viewing Answers

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent answers.
  * When I'm on the `/questions` page:
    * I can view the ten most recently posted questions.
      * So that I can see what my peers are asking. 

* As a logged in _or_ logged out user, I want to be able to view a specific question and its associated answers and comments.
  * When I'm on the `/questions/:id` page:
    * I can view the content of the question, as well as the associated answers and comments.
      * So that I can read answers and comments

### Updating Answers

* As a logged in user, I want to be able to edit my answers by clicking an Edit button associated with the answer anywhere that my answer appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors I make in my questions.

### Deleting Answers

* As a logged in user, I want to be able to delete my answers by clicking a Delete button associated with the answer anywhere that my answer appears.
  * When I'm on the `/questions`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete an answer I have posted.
      * So that when I realize I shouldn't have publicly said something, I can easily r