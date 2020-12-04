# Launch a story

Description:
This request launches a story on a Teddy bear.


HTTP request to launch a story:
```
GET http://localhost:3000/story/launch/:id/:storyId
```

Path params:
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

Path params:
```
storyId:
Type: string
Definition: id of a story
```

HTTP response if successful:
```
Code: 200
Format: JSON
Value: Architecture for the given storyId
```

# Get the list of stories









