

There are two ways of configuring Docker to use another Docker Engine UNIX socket:

By setting the DOCKER_HOST environment variable to the other engine's socket path, like export DOCKER_HOST=unix:///var/run/docker.sock

By adding the other engine's socket path to the ~/.docker/config.json file under the unix:///path/to/other/docker.sock key.