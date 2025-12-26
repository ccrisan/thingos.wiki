## File Location And Role

The following files are tested for presence and are used, in this order, to supply additional `docker compose` environment variables by executing them as shell scripts and sourcing them:
 * `/etc/docker-compose.env.sh`
 * `/boot/docker-compose.env.sh`
 * `/data/etc/docker-compose.env.sh`

## File Format

A bash shell script is expected that exports variables, e.g.:

    export BOARD_SN=$(/etc/init.d/boardsn)
