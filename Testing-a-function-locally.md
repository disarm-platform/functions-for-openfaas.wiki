Important that you are testing the _container_, not the code. The container includes

1. Build the container: `faas build` from the top-level (where `stack.yml` file exists). You'll need [Docker installed]() locally, as well as the [`faas-cli`]().

2. Start the container running: 
	- from the previous step, check the build container name (something like `Image: disarm/fn-covariate-extractor:0.0.2 built.` - take the `disarm/fn-covariate-extractor:0.0.2` part)
	-  Run this command: `docker run -it -p 8080:8080 disarm/fn-covariate-extractor:0.0.2`. This will get it running locally on port 8080 (you might need to change the second 8080 if there's a conflict on your machine).
	- Should print a few lines and then wait. You can kill it by pressing CTRL+C in this terminal 
		```bash
		❯ docker run -it -p 8080:8080 disarm/fn-covariate-extractor:0.0.2
		2019/03/04 06:54:53 Version: 0.9.14     SHA: a65df4795bc66147c41161c48bfd4c72f60c7434
		2019/03/04 06:54:53 Read/write timeout: 5s, 5s. Port: 8080
		2019/03/04 06:54:53 Writing lock-file to: /tmp/.lock
		```

	- In another terminal send an HTTP request to `localhost:8080` e.g. `curl --request 'POST' 'http://localhost:8081' -d @fn-dbscan-clusterer/function/test_req.json`
	- This request should make the first terminal print out `2019/03/04 07:22:58 Forking fprocess.`