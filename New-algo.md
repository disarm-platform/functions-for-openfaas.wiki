# Steps for creating and deploying a new algorithm on DiSARM OpenFaas

## Pre-requisites

1. OpenFaas CLI installed localled
1. Docker installed and running locally
1. DiSARM OpenFaas gateway `username` and `password` details
1. Docker Hub account and login details
1. A fast internet connection

## Steps

1. Create a local copy of an existing repo, in the right language for the new algo. There isn't currently a better way to copy the wrapper code and structure.
2. Change these files:
	- `stack.yml`: this describes the Docker image, and the name the function will have when deployed (don't want to over-write an existing algo)
	- the `requirements.txt` or `install_packages.R` files (or similar): these are for installing dependencies, and without them, the image won't build
3. Ensure your function runs locally
4. From the top-level folder (where `stack.yml` exists), run `faas up` in the terminal. This combines three steps and the 