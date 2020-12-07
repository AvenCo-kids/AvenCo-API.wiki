# /!\ WORK IN PROGRESS PAGE /!\

# Data Models Story

Data models is a page to explain the format of data received on/by the server.

On this page you can find data models of the following models:
- [Story](https://github.com/AvenCo-kids/AvenCo-API/wiki/Data-Models-Story#story)
- [StoryNode](https://github.com/AvenCo-kids/AvenCo-API/wiki/Data-Models-Story#storynode)

# Story
```typescript
{
    _id: ObjectId;
    name: string;
    startPoint: StoryNode;
}
```

# StoryNode

```typeScript
{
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
```