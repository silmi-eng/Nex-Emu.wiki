# Nes API
## 🚀 How to use the API

### Start the server
`Install dependencies and start the server.`

#### 📦 Upload ROMs to the System

```http
  POST /uploads/upload-rom
```

| Parameters  | Type       |  Required    | Description                           |
| :---------- | :--------- | :--------- | :---------------------------------- |
| `name` | `string` | yes | Game name or unique identifier |
| `payload` | `number[]` | yes  | ROM buffer converted to a byte array (Uint8Array)  |

#### 🧪 Results

#### Success 200

    
    {
        "success": true,
        "pointer": "4142d444-0439-4ede-a337-dc01e3a44de5",
        "details": {
            "name": "zelda-II.nes",
            "timestamp": "2026-01-19T13:37:04.132Z",
            "allocatedBytes": 262160
        },
        "file_duration_ms": 7200000
    }

#### Errors 400

    {
        "success": false,
        "error": "[FILE SYSTEM] ERROR WRITING -> Name has to be string"
    }

#### 🧠 Tips
#### How to generate the ROM payload

```bash
const rom = await fetch("/roms/zelda-II.nes").then(r => r.blob());

const payload = Array.from(
  new Uint8Array(await rom.arrayBuffer())
);

```