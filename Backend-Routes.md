
#API Endpoints

## Users

*  Sign Up

   *   "GET" / StaticPagesController#root

## Session

*Login

  *"POST" /api/session API::SessionsController#create

*Logout

  *"DELETE" /api/session API::SessionsController#destroy


## Stories 

*Get stories

  *"GET" /api/stories API::StoriesController#index


*create new stories

  *"POST" /api/stories API::StoriesController#create


*update stories

  *"PATCH" /api/stories/:id API::StoriesController#update


*delete stories

  *"DELETE" /api/stories/:id API::StoriesController#destroy


## Responses

*Create new response

  *"POST" /api/stories/:story_id/responses API::ResponsesController#create


*edit responses

  *"PATCH" /api/stories/:story_id/responses API::ResponsesController#update


*delete response

  *"DELETE" /api/stories/:story_id/responses API::ResponsesController#destroy


## Follows 

*Follow

  *"POST" /api/users/:user_id/follows


*Unfollow

  *"DELETE" /api/follows/:id


## Claps

*Add a clap

  *"POST" /api/stories/:story_id/claps


*remove a clap

  *"DELETE" /api/claps/:id
