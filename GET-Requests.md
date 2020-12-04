# Resume of GET requests

On this page you'll find documentation about the following requests:
- [Launch a story](https://github.com/AvenCo-kids/AvenCo-API/wiki/GET-Requests#launch-a-story)
- [Get a story](https://github.com/AvenCo-kids/AvenCo-API/wiki/GET-Requests#get-a-story)
- [Get the list of stories](https://github.com/AvenCo-kids/AvenCo-API/wiki/GET-Requests#get-the-list-of-stories)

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
Description: /!\ WORK IN PROGRESS /!\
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
Description: Architecture of the story for the given storyId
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
Description: List of names, and ids, for the given params, skip and limit
Value:
[{
    _id: string,
    name: string,
}]
```