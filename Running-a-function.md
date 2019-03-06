You run a function by issuing an HTTP request. There are many ways to construct and send the request. 

The examples below use [`curl`](https://curl.haxx.se). That's because it's most widely available, but it's the easiest to use.

## Ways of sending testing requests

Strongly recommend getting one of the desktop tool. They make it easiest to create the requests, and also to save and re-use them.

### Desktop tools
- [Insomnia](https://insomnia.rest/) - Free
- [Postman](https://www.getpostman.com/) - Free
- [Paw](https://paw.cloud) - Not free, but very powerful

### CLI tools
- [httpie](https://httpie.org)
- [curl](https://curl.haxx.se)

## Sending request



```bash
curl https://faas.srv.disarm.io/function/longrun
```


## JSON

Not straightforward:

- check the types: a string of `"1"` is not the same as the numeric value of `1`.