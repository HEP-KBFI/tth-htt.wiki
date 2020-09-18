[Docker](https://www.docker.com/) is a containerization software that allows to run virtually any computing environment of your choosing. The computing environments are stored as images that anyone can boot up and run. Users can create their own images if there are none available with the desired features. There's a public registry of containers available at [Docker Hub](http://dockerhub.com/) but companies and institutions can host their own container images. Alternatives to docker include [singularity](https://sylabs.io/singularity/). Container software is useful if you want to:
* develop your code in a computing environment that is typically available in a remote server (such as lxplus);
* provide a fixed environment for CI/CD tests;
* freeze analysis environment for reproducability purposes.

### Docker

There are many tutorials about `docker` (for example [this one](https://docker-curriculum.com/)) that can help you get started. In general, though, these are the following steps in case you want to work with a new `docker` image:
1. start `dockerd` (the `docker` daemon process). For instance, in Arch Linux the commands that starts the daemon is `systemctl start docker`;
2. pull the image with `docker pull ${IMAGE_ID}` where `${IMAGE_ID}` is an image identifier in the image registry;
3. run the image interactively (`-it`) in a `bash` session with `docker run --rm ${RUN_OPTS} -it ${IMAGE_ID} /bin/bash` such that it cleans up after itself (`--rm`);
4. optionally, end the `dockerd` process if you're done working with `docker`.

Typically, we want to run a container application that has access to CVMFS, and is capable of building CMSSW and our analysis software.
