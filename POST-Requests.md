# Resume of POST requests

On this page you'll find documentation about the following requests:
- [Post a story](https://github.com/AvenCo-kids/AvenCo-API/wiki/POST-Requests#post-a-story)
- [Post a zip of mp3](https://github.com/AvenCo-kids/AvenCo-API/wiki/POST-Requests#post-a-zip-of-mp3)
- [Post a zip of scripts](https://github.com/AvenCo-kids/AvenCo-API/wiki/POST-Requests#post-a-zip-of-scripts)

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
Description: Story information sent with the id for this story
Value:
{
    _id: string,
    name: string,
    startPoint: {
        hasScript: boolean;
        script: string;
        waitTime: number;
        speach: string;
        output: [{
            outputName: string;
            params: any;
        }];
        node: [{
            inputName: string;
            params: any;
            next: StoryNode;
            tp: boolean;
            path: string;
        }]
    }
}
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