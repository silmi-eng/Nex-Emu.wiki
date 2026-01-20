## Upload ROMs

```http
  POST /uploads/upload-rom
```

| Parameters  | Type       |  Required    | Description                           |
| :---------- | :--------- | :--------- | :---------------------------------- |
| `name` | `string` | yes | Game name or unique identifier |
| `payload` | `number[]` | yes  | ROM buffer converted to a byte array (Uint8Array)  |

## Results

|  Code | Content-Type       | Body                                | Description                               |
| ----: | ------------------ | ----------------------------------- | ----------------------------------------- |
| `200` | `application/json` | `{ success: true, results: {...} }` | ROM loaded successfully                 |
| `400` | `application/json` | `{ success: false, error }`         | Invalid data (buffer, name, or format) ||
| `500` | `application/json` | `{ success: false, error }`         | Internal server error |

#### 200 OK — Success

    {
        success: true,
        pointer: "4142d444-0439-4ede-a337-dc01e3a44de5",
        file: {
            allocatedBytes: 262160,
            details: {
                createdAt: "2026-01-20T19:47:29.242Z",
                expiresAt: "2026-01-20T19:47:29.000Z",
                expiresIn: 200000,
            }
        }
    }

## How to generate and upload the ROM payload

```bash
const rom = await fetch("/roms/zelda-II.nes").then(r => r.blob());

const buffer = await rom.arrayBuffer();

const response = await fetch('/uploads/upload-rom', {
  method: 'POST',
  headers: { 
    'Content-Type': 'application/octet-stream',
    'X-Filename': rom.name
  },
  body: buffer
});   

if (response.ok) {
  const { pointer, file } = await response.json();
}

```