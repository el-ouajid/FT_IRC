# ft_irc

A C++98 Internet Relay Chat server built for the 42 curriculum. It uses TCP sockets and `poll` to serve multiple clients in a single event loop.

## Try it locally

On Linux, install Make and a C++ compiler, then run:

```sh
make
./ircserv 6667 example-password
```

Connect your IRC client to `127.0.0.1:6667` using `example-password` as the server password. Open a second client with a different nickname, join `#demo` from both clients, and send a channel message.

## Code tour

- [Server](src/Server.cpp) accepts clients, polls sockets, and dispatches commands.
- [Parser](src/Parser.cpp) splits incoming IRC lines into commands and arguments.
- [Command handlers](commands/) implement registration, channel membership, messages, invites, topics, and operator actions.
