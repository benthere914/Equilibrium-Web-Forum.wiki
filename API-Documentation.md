## API Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Comments
* When a logged in user creates, edits or deletes a comment, it dynamically updates on the blog post page.
    * `POST /api/posts/:id/comments`
    * `PUT /api/comments/:id`
    * `DELETE /api/comments/:id`

## Likes
* When a logged in user likes/unlikes a post, it dynamically updates the blog post.
    * `POST /api/posts/:id/votes`

