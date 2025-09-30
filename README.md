# ChatApp in C

A simple command-line chat application in C using sockets.

## Features

- Real-time messaging
- Supports multiple clients
- Simple client-server architecture

## Files

- `server.c`: Chat server code
- `client.c`: Chat client code

## Usage

1. **Compile:**
    ```sh
    gcc server.c -o server
    gcc client.c -o client
    ```

2. **Run Server:**
    ```sh
    ./server
    ```

3. **Run Client:**
    ```sh
    ./client
    ```

## Example

```c
// server.c (snippet)
int server_socket = socket(AF_INET, SOCK_STREAM, 0);
// Bind, listen, accept, and handle clients...

// client.c (snippet)
int client_socket = socket(AF_INET, SOCK_STREAM, 0);
// Connect to server, send/receive messages...
```

## Requirements

- GCC compiler
- POSIX-compliant system (Linux/macOS)

## References

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/)
- [Socket Programming in C](https://www.geeksforgeeks.org/socket-programming-cc/)
