The WebSocket API establishes a live session between the client and a running NES ROM. Each connection is tied to a specific ROM instance via a unique `pointer` returned during the upload process.

---

## Connection Identifier

When a ROM is uploaded using the REST API, the server returns a `pointer`.

- This `pointer` acts as a temporary session ID.
- You must use it to establish a WebSocket connection.
- If the pointer does not exist or has expired, the connection will be rejected.

---

## Connection URL

```js
const ws = new WebSocket(
  "ws://server-ip/4142d444-0439-4ede-a337-dc01e3a44de5"
); 
```

#### Connection Behavior

- Pointer exists → Connection accepted, server sends a `welcome` message
- Pointer invalid/expired → Connection rejected, no session is created

## Initialize ROM
After a successful connection, the client must explicitly request ROM initialization:

```js
socket.send(JSON.stringify({ type: 'initialize' }));
```

## Render NES on Screen
Example of handling incoming messages and rendering frames:

```js
socket.onmessage = (e) => {
    const message = JSON.parse(e.data);

    switch (message.type) {
        case 'welcome':
            // Automatically initialize ROM
            socket.send(JSON.stringify({ type: 'initialize' }));
            break;

        case 'renders':
            // Handle frame rendering
            system.onAnimationFrame(message.data);
            break;

        case 'error':
            console.error("ROM error:", message.message);
            break;
    }
};

```

### Framebuffer Setup

```js
const SCREEN_WIDTH = 256;
const SCREEN_HEIGHT = 240;
const FRAMEBUFFER_SIZE = SCREEN_WIDTH * SCREEN_HEIGHT;

let canvas_ctx, image, framebuffer_u8, framebuffer_u32;

const system = {
    start: () => {
        const canvas = document.getElementById("nes");
        canvas_ctx = canvas.getContext("2d");
        image = canvas_ctx.getImageData(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT);

        canvas_ctx.fillStyle = "black";
        canvas_ctx.fillRect(0, 0, SCREEN_WIDTH, SCREEN_HEIGHT);

        const buffer = new ArrayBuffer(image.data.length);
        framebuffer_u8 = new Uint8ClampedArray(buffer);
        framebuffer_u32 = new Uint32Array(buffer);
    },

    onAnimationFrame: (compressed) => {
        for (let i = 0; i < FRAMEBUFFER_SIZE; i++) {
            framebuffer_u32[i] = 0xFF000000 | compressed[i];
        }

        image.data.set(framebuffer_u8);
        canvas_ctx.putImageData(image, 0, 0);
    }
};
```

### Session Flow

1. Client uploads a ROM and receives a pointer

2. Client opens a WebSocket connection using the pointer

3. Server validates the pointer

4. Server sends a welcome message

5. Client sends an initialize message

6. ROM execution begins