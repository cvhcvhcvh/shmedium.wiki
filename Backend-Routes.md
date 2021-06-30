
#API Endpoints

## Users

*  Sign Up

   *   "GET" / StaticPagesController#root

## Session

* Login

   *   "POST" /api/session API::SessionsController#create

* Logout

   *   "DELETE" /api/session API::SessionsController#destroy


## Stories 

* Get stories

    *   "GET" /api/stories API::StoriesController#index


* Create new stories

   *   "POST" /api/stories API::StoriesController#create


* Update stories

   *   "PATCH" /api/stories/:id API::StoriesController#update


* Delete stories

    *   "DELETE" /api/stories/:id API::StoriesController#destroy


## Responses

* Create new response

    *   "POST" /api/stories/:story_id/responses API::ResponsesController#create


* Edit responses

    *   "PATCH" /api/stories/:story_id/responses API::ResponsesController#update


* Delete response

    *   "DELETE" /api/stories/:story_id/responses API::ResponsesController#destroy


## Follows 

* Follow

    *   "POST" /api/users/:user_id/follows


* Unfollow

   *   "DELETE" /api/follows/:id


## Claps

* Add a clap

   *   "POST" /api/stories/:story_id/claps


* Remove a clap

   *   "DELETE" /api/claps/:id
