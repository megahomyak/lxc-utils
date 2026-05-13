# lxc utils

\- small utility programs to make LXC easier to use for me:

* `lxc-temp-create` - a program to create a temporary Debian container with the name from the first argument
* `lxc-temp-destroy` - a program to stop and destroy the container with the name from the first argument
* `lxc-temp-recreate` - like `lxc-temp-destroy` if the container with the specified name (in the first argument) exists, then `lxc-temp-create` with that same given container name. **Warning:** `lxc-temp-destroy` and `lxc-temp-create` need to be in `PATH` for `lxc-temp-recreate` to work
