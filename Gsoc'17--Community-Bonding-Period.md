There has been a lot of excitement after getting the selection from Sugar Labs in Google Summer of Code 2017. I always wanted to contribute to open source projects and I definitely believe that this is going to be a great opportunity and learning experience for me. 

Now I started talking about focus and importance of community bonding period. It is a great time to under your mentors, community as well as the code because it is really very necessary to lay out foundation properly before you can start building something on the top of it. During this period, our focus primarily consists of revising the proposal,  understanding the code base and brainstorming of what exactly we are going to make for the next 3 months. Now I will discuss a bit more about the things that I have been working on.  

The overall discussion was the around redesign the current API for the sugarizer backend so that it is according to REST API standards, and can deal a large amount of data with features like filtering and pagination. After some exchange of emails, we have finally decided the routes for the API. They look as follows:

`my function`

`
/**
 * ACTIVITIES ROUTE
 */

// fetch activity with id = org.olpcfrance.Abecedarium
"[GET]"  api/v1/activities/org.olpcfrance.Abecedarium

// fetch activity with id = org.olpcfrance.Abecedarium and fields= id,name,icon
"[GET]"  api/v1/activities/org.olpcfrance.Abecedarium?fields=id,name,icon

// fetch all activities
"[GET]"  api/v1/activities/

// fetch all activities with filter q = Abece "[shows results with name tag having 'Abece']" NOT SURE THOUGH BUT CAN BE HELPFUL
"[GET]"  api/v1/activities?q=Abece

// fetch all activities which have favorite = true | version = 2 | name = Gears
"[GET]"  api/v1/activities?favorite=true
"[GET]"  api/v1/activities?version=2
"[GET]"  api/v1/activities?name=Gears
"[GET]"  api/v1/activities?favorite=true&version=2

// fetch all activities with fields = id,name,icon
"[GET]"  api/v1/activities?fields=id,name,icon

// fetch all activities with fields = id,name,icon and sort=name|index|id  (use - for descending order & only one at a time)
"[GET]"  api/v1/activities?fields=id,name,icon&sort=-name

// fetch all activities with fields = id,name,icon and sort=name and favorite=true
"[GET]"  api/v1/activities?fields=id,name,icon&favorite=true&sort=name


/**
* USERS ROUTE
*/

// Users API

// UNAUTHENTICATED ROUTES
"[POST]"  /login
"[POST]"  /signup "<same as /api/v1/users but we need an unauthenticated version when a new user is creating his/er account>"

// AUTHENTICATED ROUTES
// same as before
"[GET]"    /api/v1/users
"[GET]"    /api/v1/users/:uid
"[POST]"   /api/v1/users
"[PUT]"    /api/v1/users/:uid

// new for admin users
"[GET]"    /api/v1/adminusers
"[GET]"    /api/v1/adminusers/:uid
"[POST]"   /api/v1/adminusers
"[PUT]"    /api/v1/adminusers/:uid

// to get french users with the name having query tarun. Would be helpful while making search panel in a dashboard.
"[GET]"   /api/v1/users?q=tarun&language=fr&page=3&limit=20

/**
* JOURNAL ROUTE
*/

// fetch shared journal id
"[GET]"    api/v1/journal/shared

// by default only metadata would be there with link pagination "MAX 10 results per page"
"[GET]"    api/v1/journal/:jid

// to get other fields, add fields=metadata,text
"[GET]"    api/v1/journal/:jid?fields=metadata,text

// To get other fields, add fields=metadata,text & to limit results use page and limit field. At the same time, Link response header will have link relations which can be used for dashboard.
// https://developer.github.com/v3/#paginationa
"[GET]"    api/v1/journal/:jid?fields=metadata,text&page=3&limit=20

//  To get all enteries of a activity with :aid in journal. "MAX 10 results per page"
"[GET]"    api/v1/journal/:jid?aid=:aid

//  To get all entries of an activity with :aid in the journal with text.
"[GET]"    api/v1/journal/:jid?aid=:aid&fields=metadata,text

//  To get all enteries of a activity with :aid in journal with text, pagination & sorting
"[GET]"    api/v1/journal/:jid?aid=:aid&fields=metadata,text&page=3&limit=20&sort=-timestamp

//  To get all enteries created by a user with id = :uid
"[GET]"    api/v1/journal/:jid?uid=:uid

//  To get other fields, add fields=metadata,text with or w/o pagination
"[GET]"    api/v1/journal/:jid?uid=:uid&fields=metadata,text
"[GET]"    api/v1/journal/:jid?uid=:uid&fields=metadata,text&page=3&limit=20

//  To get all enteries in a activity with :aid created by a user with :uid in decreasing order of timestamp
"[GET]"    api/v1/journal/:jid?uid=:uid&aid=:aid&fields=metadata,text&page=3&limit=20&sort=-timestamp

// Other routes
"[GET]"    api/v1/journal/:jid?oid=:oid
"[POST]"   api/v1/journal/:jid
"[GET]"    api/v1/journal/:jid?oid=:oid
"[PUT]"    api/v1/journal/:jid?oid=:oid
"[DELETE]" api/v1/journal/:jid?oid=:oid
`