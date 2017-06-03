## File Location And Role

The file lives at `/data/etc/modules`. It's not present by default and should be created by the user, if some kernel modules must be manually loaded. The file is used to extend the existing system file [`/etc/modules`](https://github.com/ccrisan/thingos/blob/master/board/common/overlay/etc/modules).

## File Format

Each line in the file must be the name of a kernel module, followed by any module parameters. The following example loads the V4L2 driver for the Raspberry PI camera module, supplying values for two parameters:

    bcm2835-v4l2 max_video_width=2592 max_video_height=1944

