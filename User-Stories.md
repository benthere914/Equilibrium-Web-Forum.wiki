# User Stories

## User

### Sign up
* As an unregistered user I want be able to create an account in order to create blog posts.
    * When I'm on the **signup page**
        * I want to enter my email address and password in order to create an account.
            * When I signed up successfully
                * I want the website to log me in
            * When I sign up unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want to website to retain OK data so I do not have to re-enter it (except password)

### Log In
* As an unauthenticated user I want to be able to log into my account so create and have access to content.
    * When I'm on the login page
        * I want to enter my email address and password in order to log in.
            * When I log in successfully
                * I want the website to redirect me to the **home page**.
                * I want the website's sign up and log in page to be unavailable.
                * I want the website to persist my log in session until I log out or after 2 days since last log in.
            * When I log in unsuccessfully
                * I want the website to display the sign up errors so I can try again.
                * I want the website to display a cleared log in form.
### Demo User
* As an unauthenticated and unregistered user I want to be able to visit the site as a guest with full functionality
    * When I click the 'Demo User' login button
        * I want the website to redirect me to the **home page**.
        * I want the website's sign up page to still be available.
    * As a demo user, when I click the log out button
        * I want the website to redirect me to the **home page**.
        * I want the website to remove my log in session. 
### Log Out
* As an authenticated user I want to be able to log out of my account so I can protect my account's privacy.
    * When I click the log out button
        * If I log out successfully
            * I want the website to redirect me to the **home page**.
            * I want the website to remove my log in session.
        * If I log out unsuccessfully
            * I want the website to display the log out errors so I can try again.
### Edit profile
* As an authenticated user I want to be able to edit my profile so I can personalize my account.
    * Whenever I click on _edit profile_ from my profile page
        * I want the webpage to display a form where I can edit my **username**, **email**, **password**, **color theme** (light or dark), and **biography.**

                * When I want to change my password I want the webpage to require password confirmation in order to successfully change it.
                        * If password confirmation is unsuccessful I want the webpage to display the error message.
### Delete Account
* As an authenticated user I want to be able to delete my account so I can remove myself from the site.
    * Whenever I am on the **edit profile page**
        * I want the website to display the 'delete account button' at the bottom of the page.
            * When I click on the button to delete my account, I want the webpage to require me to enter my password to successfully delete.
                * When deletion is requested, I want the webpage to log out of my user session then remove me from the user database.
                * Upon entering an incorrect password 
                    * I want the webpage to display the error message.
                * Upon 3 unsuccessful attempts
                    * I want the webpage to log me out for security purposes.
## Blog Posts
### View Blog Posts
* As any user I want to be able to view all blog posts in order to view content.
   * If logged in 
       * I want the webpage to display my customized feed on the **homepage**.
   * If not logged in
       * I want the webpage to display a popular posts feed on the **homepage**.
   * When I click on a blog post I want the webpage to redirect me to the specific post's page.
       * On the blog post page I want the webpage to display
           * The blog post which contains...
              * **Blog Title**, **Description**, **Author**, **Main Content**, **Comments** and **Follow Button**.
Post Cards 1. Title 2. Description 3. Author 4. Main Image 5. Follow



---USER STORIES---
//USERS
* As an unregistered user I want be able to create an account in order to create blog posts.(sign up)
* As an unauthenticated user I want to be able to log into my account so create and have access to content.(log in)
* As an authenticated user I want to be able to edit my profile so I can personalize my account.(edit profile)
* As an authenticated user I want to be able to delete my account so I can remove myself from the site. (delete account)
* As an unauthenticated user I want to be able to log in as a demo user in order to test out site functionality. (demo user)
//BLOG POSTS
* As any user I want to be able to view all blog posts in order to view content. (view blogs)
* As any user I want to be able to select a specific blog post in order to view its full content. (view specific blog)
* As an authenticated user I want to be able to create, edit, delete blog posts in order to share my thoughts. (create blog post)
* As an authenticated user I want to be able to upvote/downvote blog posts in order to express my feelings toward a post (upvote).
* As an authenticated user I want to be able to follow topics and authors in order to customize my content feed. (Filter feed)
* As an authenticated user I want to be able to create, edit, delete comments on blog posts in order add to the conversation. (comments)


