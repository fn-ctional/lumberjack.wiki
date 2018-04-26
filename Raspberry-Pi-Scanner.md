You can download the latest source code for the Raspberry Pi scanner [here](https://github.com/fn-ctional/lumberjack/releases).

## Dependencies

* libcurl (tested against version 7.58.0)
* gcc     (tested against version 7.2.1, for compilation) 

## Building

Executing `make` in the root of the project will compile the program and place the executable in `./bin/scan`.

## Configuration

A configuration file called `.lumberjack` needs to be placed in the user's home directory with the following fields:

`path:` The URL to which scan values are sent.

`login:` The URL to which login requests are sent.

`source:` The path of the input source device file, usually in `/dev/input`.

`username:` The username for authentication.

`password:` The password for authentication.
