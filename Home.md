# High level game plan

## How it works

Instructor prepares problems in github repo. We only will care about files called *.js (no DOM, not backend, etc).
Instructor comes to app and signs in / up, creates a "pset" and points it to github repo. Students are notified and they have the ability to post their solutions for discussion.

Information Schema:

```json
{
  "users": {
    "id": {
      "psets": ["..."],
      "comments": ["..."]
    }
  },
  "psets": {
    "id": {
      "githubrepo": "<string>"
    }
  },
  "comments": {
    "id": {
      "fileId": "<string>",
      "linenumber": "<string>",
      "body": "<string>",
      "userid": "<string>"
    }
  },
  "file": {
    "id": {
      "psetId": "<string>"
    }
  }
}
```


## Implementation

1. get firebase up and running
2. create a firebase.js (or something) that defines all the db query and data update methods
3. build UI