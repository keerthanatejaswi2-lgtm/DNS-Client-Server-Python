# DNS Client–Server Using Python

## Project Overview

This project demonstrates a basic DNS (Domain Name System) lookup workflow using Python socket programming. A client sends a domain name to a server over a TCP connection. The server uses Python's socket-based hostname resolution function to retrieve the IPv4 address(es) and sends the result back to the client.

This is a Computer Networks laboratory project demonstrating client-server communication, TCP sockets, and hostname resolution.

## Objectives

- Understand TCP client-server communication.
- Create and use sockets in Python.
- Send a domain-name query from a client to a server.
- Resolve a hostname into IPv4 address(es) on the server.
- Return the result to the client and display it.

## Technologies Used

- Python 3
- `socket` standard library
- TCP (Transmission Control Protocol)
- IPv4 loopback address (`127.0.0.1`)

## Project Structure

```text
DNS-Client-Server-Python/
└── EXPERIMENT_2/
    ├── DNS_server.py
    ├── DNS_clint.py
    ├── dns_server_output.png
    └── dns_clint_server.png
```

> The original client filename is `DNS_clint.py` (including the spelling `clint`). You can keep this filename or rename it to `DNS_client.py`, updating the run command accordingly.

## How It Works

1. The server creates a TCP socket.
2. The server binds to `127.0.0.1` on port `5000` and listens for client connections.
3. The client creates a TCP socket and connects to the server.
4. The client asks the user to enter a domain name.
5. The client sends the domain name to the server.
6. The server receives the domain and calls `socket.gethostbyname_ex()` to obtain IPv4 address information using the machine's configured name-resolution facilities.
7. The server sends the result (or an error message) back to the client.
8. The client displays the response and closes its connection.

## Requirements

- Python 3 installed on your computer.
- Two terminals to run the server and client.
- Internet or working system DNS configuration for resolving public domain names.

## How to Run

Open a terminal in the project folder.

### 1. Start the server

```bash
python DNS_server.py
```

The server should display:

```text
DNS Server is running...
Waiting for client connection...
```

### 2. Start the client

Open a second terminal in the same folder and run:

```bash
python DNS_clint.py
```

### 3. Enter a domain name

For example:

```text
Enter domain name: google.com
```

The client displays the IP address(es) returned by the server. The exact addresses may vary depending on DNS responses and network configuration.

## Configuration

The client and server use the same host and port:

```python
HOST = "127.0.0.1"
PORT = 5000
```

The loopback address is suitable for running both programs on the same computer. For communication between different computers, configure the server to bind to an appropriate network interface and set the client to connect to the server's reachable IP address.

## Error Handling

The programs include handling for common situations:

- The client reports when the server is not running.
- The server reports when a domain name cannot be resolved.
- The client reports network errors.
- The server handles invalid text received from the client.

## Learning Outcomes

After completing this experiment, you should understand:

- The basic structure of TCP socket communication.
- How a client connects to a server.
- How data is sent and received through sockets.
- How Python can resolve a hostname into IP addresses.
- How to handle basic network and name-resolution errors.

## Important Note

This is an educational DNS-resolution demonstration. It does not implement the DNS wire protocol or send DNS packets directly to a DNS server. Instead, the Python server uses the operating system's configured hostname-resolution mechanism through `socket.gethostbyname_ex()`.

## Author

**KEERTHANA TEJSWI**

Computer Science and Engineering – Artificial Intelligence & Machine Learning

## License

This project is available for educational and learning purposes.
