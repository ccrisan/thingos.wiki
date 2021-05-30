## File Location And Role

The file can be found at `/data/etc/cpufreq.conf`. It can be provisioned using `/boot/cpufreq.conf` and uses `/etc/cpufreq.conf` as a default.

The file contains settings for the CPU frequency management.

## File Format

This is a simple shell script that should contain only `NAME="value"` lines. The file is *sourced* by the cpufreq init script.

## Available Variables

##### `CPU_FREQ_GOVERNOR`

Sets the CPU frequency governor to be used. Defaults to `ondemand`.

##### `CPU_FREQ_MIN`

Sets the minimum scaling frequency (in kHz). Leave empty for default platform value.

##### `CPU_FREQ_MAX`

Sets the maximu,m scaling frequency (in kHz). Leave empty for default platform value.
