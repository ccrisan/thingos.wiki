## File Location And Role

The file lives at `/data/etc/docker-compose.yml`. It can be provisioned using `/boot/docker-compose.yml` and uses `/etc/docker-compose.yml` as a default. The file is not present by default and should be created by the user, if a docker-compose project is needed.

If the file is present, a [docker-compose](https://docs.docker.com/compose/) project will be started on your system, with the services described by it.

**Note** that the following packages are not enabled by default in thingOS and must be enabled for docker/docker-compose to work: `docker-cli`, `docker-engine`, `docker-compose` and `fuse-overlayfs`.

## File Format

See the [Compose file reference](https://docs.docker.com/compose/compose-file/) for a full reference.

**Note**: it is recommended that you run your docker-compose services in "host" network mode, so that they behave like local services running directly on the host, from a network point of view.
