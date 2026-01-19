NES API is a cloud-based system designed to upload, manage, and execute NES games remotely.

The platform allows NES ROMs to be introduced into the system temporarily, executed on demand, and discarded after their lifecycle ends.

This API is intended for clients that want to stream, control, or experiment with NES game execution without relying on local emulation.

---

## What Is This Project?

NES API is not a traditional emulator.

It is a backend service that runs NES games in the cloud, exposing control and execution through a structured API.

Games are:
- Uploaded dynamically
- Stored temporarily
- Executed on demand
- Automatically cleaned up after their session ends

This makes the system ideal for short-lived sessions, testing environments, and remote gameplay scenarios.

---

## Architecture Overview

The platform is composed of two main layers:

### 1. REST API
Used for:
- Uploading ROMs
- Validating game data
- Allocating system resources

### 2. WebSocket API
Used for:
- Starting ROM execution
- Controlling runtime behavior
- Receiving execution events

---

## Documentation

- [**ROM Upload**](https://github.com/silmi-eng/Nex-Emu/wiki/Upload-ROMs) – How to upload games to the system  
- [**WebSocket API**](https://github.com/silmi-eng/Nex-Emu/wiki/WebSocket-API) – How to connect and control execution  
- [**Client Examples**](https://www.github.com/octokatherine) – Integration examples

---
