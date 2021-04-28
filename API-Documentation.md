# API-Routes
Our app (DDIY) uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Voting

The user vote on an answer without reloading the page or redirecting the user.
* POST /api/votes
The user can update a previous vote.
* PUT /api/votes/:id
The user can remove a previously submitted vote (by deselecting).
* DELETE /api/votes/:id
