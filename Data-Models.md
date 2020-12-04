





# Data Models

/!\ WORK IN PROGRESS PAGE /!\

Data models is a page to explain the format of data received on the server.

On this page you can find data models of the following models:
- StoryNode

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