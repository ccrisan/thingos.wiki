## File Location And Role

The following files are tested for presence and are used, in this order, to supply `docker compose` environment variables:
 * `/etc/docker-compose.env`
 * `/boot/docker-compose.env`
 * `/data/etc/docker-compose.env`

## File Format

This is a environment file that should contain only `NAME="value"` lines.