
#API Endpoints

## HTML
GET / StaticPagesController#root
API Endpoints

## Users

*  Sign Up

   *   "POST /api/users"

## Session

* Login

   *   "POST" /api/session 

* Logout

   *   "DELETE" /api/session 


## Stories 

* Get stories

    *   "GET" /api/stories 


* Create new stories

   *   "POST" /api/stories


* Update stories

   *   "PATCH" /api/stories/:id 


* Delete stories

    *   "DELETE" /api/stories/:id 

## Responses

* Create new response

    *   "POST" /api/stories/:story_id/responses


* Edit responses

    *   "PATCH" /api/stories/:story_id/responses 


* Delete response

    *   "DELETE" /api/stories/:story_id/responses 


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
