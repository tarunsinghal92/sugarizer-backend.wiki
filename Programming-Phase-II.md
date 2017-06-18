This was a pretty productive week and we are finally done with all the changes related to the backend of the sugarizer server. We have made tons of new updates and tried to include as many features as we can. So finally, the API routes look as follows: 

```
// Register auth API
app.post('/login', auth.login);
app.post('/signup', auth.signup);

// Register activities list API
app.get("/api/v1/activities", activities.findAll);
app.get("/api/v1/activities/:id", activities.findById);

// Register users API
app.get("/api/v1/users", users.findAll);
app.get("/api/v1/users/:uid", users.findById);
app.post("/api/v1/users", users.addUser);
app.put("/api/v1/users/:uid", users.updateUser);
app.delete("/api/v1/users/:uid", users.removeUser);

// Register stats API
app.get("/api/v1/stats", stats.findAll);
app.post("/api/v1/stats", stats.addStats);
app.delete("/api/v1/stats", stats.deleteStats);

// Register journal API
app.get("/api/v1/journal", journal.findAll);
app.get("/api/v1/journal/:jid", journal.findJournalContent);
app.post("/api/v1/journal/:jid", journal.addEntryInJournal);
app.put("/api/v1/journal/:jid", journal.updateEntryInJournal);
app.delete("/api/v1/journal/:jid", journal.removeInJournal);
```

We will talk about few important changes in the following section of the blog.

`[GET] /api/v1/journal` will result in

```json
[
    {
        "_id": "5946d4fc9f0e36686c50a548",
        "shared": true
    },
    {
        "_id": "5946ecbc11e5015e72953751",
        "shared": false
    }
]
```

Similarly, `[GET] /api/v1/journal?type=shared` will result in

```json
[
    {
        "_id": "5946ecbc11e5015e72953751",
        "shared": true
    }
]
```

`[GET] /api/v1/journal/5946ecbc11e5015e72953751` will result in entries in this format. Filters, sorting and field limiting can be applied subsequently to get more desired results.

```json
{
    "entries": [],
    "offset": 0,
    "limit": 10,
    "total": 0,
    "links": {}
}
```

`[GET] /api/v1/journal/5946ecbc11e5015e72953751?sort=-timestamp&fields=text,metadata&aid=org.france.PaintActivity`

```json
{
    "entries": [],
    "offset": 0,
    "limit": 10,
    "total": 0,
    "links": {}
}
```

More details will be available about each route probably by next week when we are done with the documentation of the API.

Stay Tuned!