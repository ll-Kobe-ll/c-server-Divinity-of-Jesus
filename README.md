# c-server-Divinity-of-Jesus
A from-scratch TCP/HTTP server implementation in C showcasing low-level network programming. Built to understand how web servers work at the system level while exploring theological evidence through scripture.


## Features

- Socket programming (bind, listen, accept)
- HTTP protocol implementation from scratch
- Multi-connection handling with fork()
- Serves static HTML with proper HTTP headers
- File I/O for dynamic content loading


## Content

Serves a comprehensive research page featuring:
- 100+ scripture references from the King James Version
- Direct declarations of divinity
- Old Testament prophecies fulfilled
- Historical and logical evidence
- Non-Christian historical sources


## Technical Implementation

**Core networking concepts:**
- `getaddrinfo()` for address resolution
- `socket()`, `bind()`, `listen()`, `accept()` system calls
- TCP connection handling
- HTTP response formatting (status codes, headers, body)
- Process forking for concurrent connections
- Proper memory management in C


**HTTP Protocol:**
```
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: [size]

[HTML content]
```


## Running Locally
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/c-server-Divinity-of-Jesus.git
cd c-server-Divinity-of-Jesus

# Compile
gcc src/server.c -o server

# Run the server
./server

# Visit in browser
http://localhost:3490
```


## Project Structure
```
.
├── server.c          # Main C server implementation
├── jesus_is_king.html     # Content page with Biblical research
└── README.md         # This file
```

## What I Learned

- **Low-level networking**: How TCP/IP actually works under the hood
- **HTTP protocol**: The structure browsers expect (not just "send some text")
- **System calls**: Direct interaction with OS networking APIs
- **The socket lifecycle**: Create → Bind → Listen → Accept → Send/Receive → Close
- **Why frameworks exist**: Building even basic routing is complex in C


## Key Insights

1. **Beej's Guide teaches sockets, not HTTP**: Had to learn HTTP protocol separately to make browsers work
2. **Content-Type matters**: Browsers download files without proper headers
3. **Fork vs threads**: Simple multi-connection handling but not production-scale
4. **File serving**: Dynamic content loading requires careful memory management


## Resources

- [Beej's Guide to Network Programming](https://beej.us/guide/bgnet/) - Socket programming fundamentals
- [HTTP/1.1 Specification (RFC 2616)](https://www.w3.org/Protocols/rfc2616/rfc2616.html) - Protocol details
- [MDN HTTP Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP) - Understanding web protocols


## Why This Project?

This project serves two purposes:
1. **Technical**: Understanding how web servers work at the lowest level before using frameworks
2. **Personal**: Exploring theological questions through comprehensive Biblical research
