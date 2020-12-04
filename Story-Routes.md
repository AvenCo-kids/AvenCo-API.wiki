# Resume of Story routes

On this page you'll find documentation about the following requests:
- Launch a story
- Get a story
- Get the list of stories
- Post a story
- Delete a story
- Post a zip of mp3
- Post a zip of scripts


# Launch a story

Description:
This request launches a story on a Teddy bear.


HTTP request to launch a story:
```
GET http://localhost:3000/story/launch/:id/:storyId
```

Path param(s):
```
id:
Type: string
Definition: id of the teddy bear

storyId:
Type: string
Definition: id of the story
```

HTTP response if successful:
```
Code: 200
Format: Text
Value: "Not implemented"
```

# Get a story

Description:
This request returns the architecture of a given story.
It returns the story architecture without the transcription of the script.


HTTP request to get a story:
```
GET http://localhost:3000/story/:storyId
```

Path param(s):
```
storyId:
Type: string
Definition: id of a story
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: Architecture of the story for the given storyId
```

# Get the list of stories

Description:
This request returns the list of stories available on the server database.

HTTP request to get the list of the stories:
```
GET http://localhost:3000/story?limit=10&skip=0
```

Query param(s):
```
skip:
Type: number
Definition: Offset of the list to give

limit:
Type: number
Definition: How much the list can have
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: List of names, and ids, for the given params, skip and limit
```

# Post a Story

Description:
Create a story in the database.


HTTP request to post a story:
```
POST http://localhost:3000/story
```

Body:
```
Body:
Type: JSON
Definition: Information about the story
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: Story information sent with the id for this story
```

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
Value: "ok"
```

# Post a zip of mp3

Description:
Post a zip of .mp3 for a given story.


HTTP request to post a story:
```
POST http://localhost:3000/story/{{story_id}}/mp3
```

Path param(s):
```
storyId:
Type: string
Definition: id of the given story to post the zip of .mp3
```

Body:
```
Body:
Type: file
Definition: Contains file type and file content
```

# Post a zip of scripts

Description:
Post a zip of scripts for a given story.


HTTP request to post a story:
```
POST http://localhost:3000/story/{{story_id}}/script
```

Path param(s):
```
storyId:
Type: string
Definition: id of the given story to post the zip of scripts
```

Body:
```
Body:
Type: file
Definition: Contains file type and file content
```