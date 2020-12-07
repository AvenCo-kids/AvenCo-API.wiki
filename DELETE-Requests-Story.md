# Resume of DELETE requests

On this page you'll find documentation about the following requests:
- [Delete a story](https://github.com/AvenCo-kids/AvenCo-API/wiki/DELETE-Requests-Story#delete-a-story)

# Delete a story

Description:
Delete a story in the database.


HTTP request to post a story:
```
DELETE http://localhost:3000/story/:storyId
```

Path param(s):
```
storyId:
Type: string
Definition: id of the given story to delete
```

HTTP response if successful:
```
Code: 200
Format: JSON
Description: Status of the action
Value:
"ok"
```