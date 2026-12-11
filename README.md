# Multiple TCP – Java Group Chat

A simple multi-client TCP group chat server built in Java. Multiple clients can connect to the server and exchange messages in real time.

## How It Works

| Class | Role |
|---|---|
| `Server` | Listens on port `9999`, spawns a thread per client |
| `ClientHandler` | Runs on its own thread, broadcasts messages to all other clients |
| `Client` | Connects to the server, sends and receives messages |

## Requirements

- Java 17+

## Run

Open **two terminals** — one for the server, one (or more) for each client.

### 1. Compile

```bash
cd src
javac Server.java ClientHandler.java Client.java
```

### 2. Start the Server

```bash
java Server
```

### 3. Start a Client (repeat for each user)

```bash
java Client
```

Enter a username when prompted. Type messages and press **Enter** to send. Messages are broadcast to all other connected clients.

> **Note:** Start the server before any clients. All parties must be on the same machine (or replace `localhost` in `Client.java` with the server's IP for LAN use).
