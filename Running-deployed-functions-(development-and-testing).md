You run a function by issuing an HTTP request. There are many ways to construct and send the request. We're going to work through a few different ways and tools.

- The examples below use [httpie](https://httpie.org): you'll need to install it, but it's easier to use than `curl`, and defaults to printing headers and better-formatted response. Some examples of [curl](#examples-using-curl) are given at the bottom.
- The commands below starting with a `$` are to type/paste straight into a terminal (without the first `$`).

## Ways of sending testing requests

We strongly recommend getting one of the desktop tools. They make it easiest to create the requests, and also to save and re-use the requests.

### Desktop tools
- [Insomnia](https://insomnia.rest/) - Free
- [Postman](https://www.getpostman.com/) - Free
- [Paw](https://paw.cloud) - Not free, but very powerful

### CLI tools
- [httpie](https://httpie.org)
- [curl](https://curl.haxx.se)

### Applications

See [other page]

## Sending a simple request from command line

We'll use the `longrun` function, which is really only for testing use, and simply starts counting for a default of 10 seconds (configurable with a `delay_s` parameter):

### Simplest request

```bash
$ http POST https://faas.srv.disarm.io/function/longrun
```


### Simplest request with a single parameter

Adding a parameter to get it to wait only 1 second:

```bash
$ http POST https://faas.srv.disarm.io/function/longrun \
    'Content-Type':'application/json' \
    delay_s:=0.5
```


### Sending a request file using `cat`

If you have a valid JSON file which contains a complete request, you can send this 

```bash
$ cat req.json | http https://faas.srv.disarm.io/function/longrun
```



### Sending a request using `echo`

```bash
$ echo '{"delay_s": 0.5}' | http https://faas.srv.disarm.io/function/longrun
```


## JSON

Writing valid JSON is not immediately straightforward:

- check the types: a string of `"1"` is not the same as the numeric value of `1`.
- punctuation is really import: the double-quote marks, square-braces, curly-braces and commas are ALL important
- use a 'linter': something like [JSON Lint](https://jsonlint.com) can tell you straightaway if you're trying to send valid JSON or not (but not necessarily _where_ the problem is...)
- it's 'all-or-nothing': a final missing brace can invalidate the whole JSON, and make it hard for the linter to point you in the right direction

## Examples using `curl`

For reference (and these might be out-of-date or not match the examples above)

Simplest request:
```bash
$ curl -X POST https://faas.srv.disarm.io/function/longrun
```

Simplest request with single parameter (also the `echo` example above)
```bash
$ curl -X POST" "https://faas.srv.disarm.io/function/longrun" \
    -H 'Content-Type: application/json' \
	-d '{"delay_s": 0.5}'
```

Use request from a file
```bash
curl -X POST https://faas.srv.disarm.io/function/longrun \
	--data-binary '@./req.json'
```


