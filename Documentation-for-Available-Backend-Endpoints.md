Below you can find a list of endpoints currently active. This list will be updated accordingly as new endpoints are implemented.

#### Event endpoints
- /api/v1/events/ -> **GET** request returns all events in the database.
- /api/v1/events/ -> **POST** request creates a new event, arguments should be supplied inside request's body (name, price and artist fields are required).
- /api/v1/events/< event_id > -> **GET** request returns event with given id.
- /api/v1/events/edit/< event_id > -> **PATCH** request modifies the event with given id. Fields that will be modified should be sent with request body. Only its creator can edit the event.
- /api/v1/events/delete/< event_id > -> **DELETE** request deletes the event with given id from database. Only the creator and superusers can delete an event.
- /api/v1/events/search/?search=<keyword> -> **GET** request returns a list of events that contain the keyword. The fields that are being searched are "info", "name", "country", "city" and "artist".
- /api/v1/events/homepage/<page> -> **GET** request returns events sorted by event date. Closest date appears first. Page argument starts from 0 and each value returns the next 10 events.
- /api/v1/events/rate/< event_id >/<new_rating> -> **GET** request updates the event with given id with the new rating and returns the calculated rating. New rating is expected to be a positive integer.
- /api/v1/events/rate/< event_id >/<new_rating> -> **DELETE** request clears any previous rating by current user from the target event. new_rating field is irrelevant, you can give an arbitrary number, but a number has to be given in order for this endpoint to work.
- /api/v1/events/flag/< event_id > -> **GET** request returns the current rating and a list of people that has flagged this event as inappropriate. Only superusers can use this to check how many people have flagged the event.
- /api/v1/events/flag/< event_id > -> **POST** request makes the current user flag this event as inappropriate.
- /api/v1/events/flag/< event_id > -> **DELETE** request removes the inappropriate flag that was set before by the user.

#### User endpoints
- /api/v1/users/ -> **GET** request returns all users in the database.
- /api/v1/users/< user_id > -> **GET** request returns user with given id.
- /api/v1/users/edit/< user_id > -> **PATCH** request modifies the user with given id. Fields that will be modified should be sent with request body. Users can only modify themselves.
- /api/v1/users/delete/< user_id > -> **DELETE** request deletes the user with given id from database. Only the superusers can delete a user.
- /api/v1/users/search/?search=<keyword> -> **GET** request returns a list of users that contain the keyword. The fields that are being searched are "first_name", "last_name", "country", "city" and "username".
- /api/v1/users/rate/< user_id >/<new_rating> -> **GET** request updates the user with given id with the new rating and returns the calculated rating. New rating is expected to be a positive integer.
- /api/v1/users/rate/< user_id >/<new_rating> -> **DELETE** request clears any previous rating by current user from the target user. new_rating field is irrelevant, you can give an arbitrary number, but a number has to be given in order for this endpoint to work.
- /api/v1/users/getpic/< user_id > -> **GET** request returns the profile picture of the user with given id.
- /api/v1/users/flag/< user_id > -> **GET** request returns the current rating and a list of people that has flagged this user as inappropriate. Only superusers can use this to check how many people have flagged the event.
- /api/v1/users/flag/< user_id > -> **POST** request makes the current user flag target user as inappropriate.
- /api/v1/users/flag/< user_id > -> **DELETE** request removes the inappropriate flag on target user that was set before by the current user.
- /api/v1/users/attend/< event_id > -> **GET** request adds the current user to the attendant list of the event with given id (therefore marks user as attending / attended).
- /api/v1/users/attend/< event_id > -> **DELETE** request removes the current user from the attendant list of the event with given id (therefore marks user as not attending).
- /api/v1/users/interest/< event_id > -> **GET** request adds the current user to the interested list of the event with given id (therefore marks user as interested).
- /api/v1/users/interest/< event_id > -> **DELETE** request removes the current user from the interested list of the event with given id (therefore marks user as not interested).
- /api/v1/users/follow/< user_id > -> **GET** request follows the target user for the current user.
- /api/v1/users/follow/< user_id > -> **DELETE** request unfollows the target user for the current user.
- /api/v1/users/block/< user_id > -> **GET** request blocks the target user for the current user.
- /api/v1/users/block/< user_id > -> **DELETE** request removes the block of the target user for the current user.
- /api/v1/users/watch/< tag_id > -> **GET** request adds the target tag to watching tags for current user.
- /api/v1/users/watch/< tag_id > -> **DELETE** request removes the target tag from watching tags for the current user.
- /api/v1/users/blockTag/< tag_id > -> **GET** request blocks target tag for current user.
- /api/v1/users/blockTag/< tag_id > -> **DELETE** request unblocks target tag for the current user.

#### Tag endpoints
- /api/v1/tags/ -> **GET** request returns all tags in the database.
- /api/v1/tags/ -> **POST** request creates a new tag in the database. "name" argument should be supplied in header's body.
- /api/v1/tags/< id > -> **GET** request returns tag with given id.
- /api/v1/tags/edit/< id > -> **PATCH** request modifies the tag with given id. "name" argument should be supplied in header's body (only name can be directly modified).
- /api/v1/tags/delete/< id > -> **DELETE** request deletes the tag with given id from database. Only the superusers can delete a tag.
- /api/v1/tags/search/?search=<keyword> -> **GET** request returns a list of tags that contain the keyword. "name" fields of the tags are searched.

## Comments
For practical reasons, comments are divided into two classes as _EventComment_ and _UserComment_ classes. As names suggest, _EventComment_ class is for the comments that will show up on event pages, while _UserComment_ class is for the comments that will show up on user pages. The endpoints of two are very very similar.

#### UserComment endpoints
- /api/v1/usercomments/ -> **GET** request returns all UserComments in the database.
- /api/v1/usercomments/ -> **POST** request creates a new UserComment. Required fields must be passed inside the request body. Here, required fields are "title", "content" and "user_id". "user_id" argument decides to which user you are commenting on. Author of the comment is automatically set to the creating user, and date-time is set to current server time.
- /api/v1/usercomments/< id > -> **GET** request returns UserComment with given id.
- /api/v1/usercomments/edit/< id > -> **PATCH** request modifies the UserComment with given id. Fields that will be modified should be sent with request body. Only the author can edit the comment. 
- /api/v1/usercomments/delete/< id > -> **DELETE** request deletes the UserComment with given id from database. Only the author and superusers can delete a comment.
- /api/v1/usercomments/search/?search=<keyword> -> **GET** request returns a list of UserComments that contain the keyword. The fields that are being searched are "title", "content" and "author".
- /api/v1/usercomments/rate/< comment_id >/<new_rating> -> **GET** request gives an upvote or downvote to a comment by current user. new_rating field should be -1 for downvote and 1 for upvote.
- /api/v1/usercomments/rate/< comment_id >/<new_rating> -> **DELETE** request clears any previous rating by current user from the target comment. Here new_rating field is irrelevant, you can give an arbitrary number, but a number has to be given in order for this endpoint to work.
- /api/v1/usercomments/flag/< comment_id > -> **GET** request returns the current rating and a list of people that has flagged this comment as inappropriate. Only superusers can use this to check how many people have flagged the comment.
- /api/v1/usercomments/flag/< comment_id > -> **POST** request makes the current user flag target comment as inappropriate.
- /api/v1/usercomments/flag/< comment_id > -> **DELETE** request removes the inappropriate flag on target comment that was set before by the current user.

#### EventComment endpoints
- /api/v1/eventcomments/ -> **GET** request returns all EventComments in the database.
- /api/v1/eventcomments/ -> **POST** request creates a new EventComment. Required fields must be passed inside the request body. Here, required fields are "title", "content" and "event_id". "event_id" argument decides to which event you are commenting on. Author of the comment is automatically set to the creating user, and date-time is set to current server time.
- /api/v1/eventcomments/< id > -> **GET** request returns EventComment with given id.
- /api/v1/eventcomments/edit/< id > -> **PATCH** request modifies the EventComment with given id. Fields that will be modified should be sent with request body. Only the author can edit the comment. 
- /api/v1/eventcomment/delete/< id > -> **DELETE** request deletes the EventComment with given id from database. Only the author and superusers can delete a comment.
- /api/v1/eventcomments/search/?search=<keyword> -> **GET** request returns a list of EventComments that contain the keyword. The fields that are being searched are "title", "content" and "author".
- /api/v1/eventcomments/rate/< comment_id >/<new_rating> -> **GET** request gives an upvote or downvote to a comment by current user. new_rating field should be -1 for downvote and 1 for upvote.
- /api/v1/eventcomments/rate/< comment_id >/<new_rating> -> **DELETE** request clears any previous rating by current user from the target comment. Here new_rating field is irrelevant, you can give an arbitrary number, but a number has to be given in order for this endpoint to work.
- /api/v1/eventcomments/flag/< comment_id > -> **GET** request returns the current rating and a list of people that has flagged this comment as inappropriate. Only superusers can use this to check how many people have flagged the comment.
- /api/v1/eventcomments/flag/< comment_id > -> **POST** request makes the current user flag target comment as inappropriate.
- /api/v1/eventcomments/flag/< comment_id > -> **DELETE** request removes the inappropriate flag on target comment that was set before by the current user.

## Images
Events and Users have a field named "images" which is a list that includes eventImage ids or userImage ids, respectively.

#### UserImage endpoints
- /api/v1/userimages/ -> **GET** request returns all images for all users in the database.
- /api/v1/userimages/ -> **POST** request with an image file in the body as "content" uploads an image. Image's user is the user which is logged in.
- /api/v1/userimages/< userImage_id > -> **GET** request returns userImage with given id. With the link in "content" you can access the image.

#### EventImage endpoints
- /api/v1/eventimages/ -> **GET** request returns all images for all events in the database.
- /api/v1/eventimages/ -> **POST** request with an image file in the body as "content" uploads an image. You should also give an "event_id" in request body, which will be the id of the event which this image belongs to.
- /api/v1/eventimages/< eventImage_id > -> **GET** request returns eventImage with given id. With the link in "content" you can access the image.

_**Note:** For nearly all requests, user must be authenticated (authentication token must be sent in the header of the request)._

_**Note:** Please pay attention to the fact that some of the urls have a slash "/" at the end. If you forget to put this slash, or put an extra slash at the end of a url that shouldn't have one, you will get an error message saying "page not found"._

_**Note:** For any further questions, you can message OmegaIV._