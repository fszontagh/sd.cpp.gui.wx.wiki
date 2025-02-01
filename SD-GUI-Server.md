**_These features are available from version 0.2.5_**

# What is this?

The **Stable Diffusion GUI Server** is a variant of the Desktop GUI, designed to run Stable Diffusion in headless or server mode. Its primary function is to provide remote access and automated processing capabilities.

The server consists of the following components:

- A simple queue manager, similar to the built-in Queue Manager in the GUI.

- A TCP socket server that handles client connections.

- An external process handler, which operates similarly to the GUI's process handler and performs the same tasks.

- A basic model manager for internal model handling.

## How can I connect to the server?

The server uses a custom binary protocol that is compatible with the GUI.

To manage connections to multiple servers in the GUI, navigate to **Settings -&gt; Servers**.

## OS Compatibility

The server is currently supported only on Linux-based operating systems. On Windows, it can be run using WSL or within a Docker container.

To install the server, you can either download prebuilt packages or build it from the source code.

## Model File Management

There is no automated method for managing model files on the server, similar to the GUI's limitations. Model files cannot be added or removed while the server is running.

To add models:

1. Stop the server.

2. Place the new model files in the designated directory.

3. Restart the server.

Upon startup, the server scans model directories for new files. If a new model is detected, the server generates an SHA-256 hash of its contents. Models cannot be used without this hash, as it serves as their unique identifier on the client side.

## Security

Currently, TCP communication is **not** encrypted, making it susceptible to interception and reverse engineering.

For authentication, the server requires a unique **auth key**, which must be provided by clients to establish a connection. A server can handle only one auth key at a time.

Upon connection, the server requests authentication from the client. If the client fails to respond or provides an empty auth key, the server will terminate the connection. This behavior is configurable via the server's configuration file.

### Future Security Enhancements

In upcoming releases, optional SSL/TLS encryption will be implemented to secure connections.
