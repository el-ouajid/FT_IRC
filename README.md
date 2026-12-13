# ft_irc

A C++98 Internet Relay Chat server developed as part of the 42 curriculum.

## Features
- TCP client/server communication
- Client registration and authentication
- Channel membership, messaging and operator commands
- Modular server, client, channel and command parsing components

## Build and run
Requires a C++ compiler and Make on Linux.

```sh
make
./ircserv 6667 example-password
```

Connect using an IRC client on localhost, port 6667, with the configured password.

## Technical focus
Socket programming, protocol parsing, state management and object-oriented design under C++98 constraints.
