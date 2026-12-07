<div align="center">
  <img src="logo.jpg" alt="qXParallel-Network logo" width="220">

# qXParallel-Network

**The network that controls everything in this skillset if it uses network.**

[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)
[![GitHub](https://img.shields.io/badge/GitHub-qXParallel-181717?logo=github)](https://github.com/qXParallel)

</div>

## Overview

`qXParallel-Network` is the public network layer for the qXParallel ecosystem. Its goal is to provide a consistent, reusable way for skills and applications to connect, exchange data, and coordinate across supported runtimes.

> **Status:** This project is being initialized. A stable public API, protocol, and language implementation files are not published yet. The examples below describe the intended usage and should be updated once the implementation is available.

## Links

- [qXParallel Organization](https://github.com/qXParallel)
- [qXParallel-Network Repository](https://github.com/qXParallel/qXParallel-Network)
- [Repository Issues](https://github.com/qXParallel/qXParallel-Network/issues)
- [Pull Requests](https://github.com/qXParallel/qXParallel-Network/pulls)
- [Discussions](https://github.com/qXParallel/qXParallel-Network/discussions)
- [Apache License 2.0](LICENSE)

## Installation

Installation instructions will depend on the final runtime implementation. Until packages are published, clone the repository:

```bash
git clone https://github.com/qXParallel/qXParallel-Network.git
cd qXParallel-Network
```

## Usage

The examples illustrate the intended qXParallel-Network connection pattern. Replace names and methods with the exported API once implementation code is available.

### Python

```python
from qxparallel_network import QXNetwork

network = QXNetwork(
    endpoint="https://network.example.com",
    api_key="YOUR_API_KEY",
)

network.connect()
network.send("skill:event", {"message": "Hello from Python"})

response = network.request("skill:status", {})
print(response)

network.close()
```

### Lua

```lua
local QXNetwork = require("qxparallel.network")

local network = QXNetwork.new({
    endpoint = "https://network.example.com",
    apiKey = "YOUR_API_KEY"
})

network:connect()
network:send("skill:event", {
    message = "Hello from Lua"
})

network:request("skill:status", {}, function(response)
    print(response)
end)

network:close()
```

### JavaScript / Web

#### Browser

```html
<script type="module">
  import { QXNetwork } from "./qxparallel-network.js";

  const network = new QXNetwork({
    endpoint: "https://network.example.com",
    apiKey: "YOUR_API_KEY",
  });

  await network.connect();
  await network.send("skill:event", { message: "Hello from the browser" });

  const response = await network.request("skill:status", {});
  console.log(response);

  network.close();
</script>
```

#### Node.js

```javascript
import { QXNetwork } from "qxparallel-network";

const network = new QXNetwork({
  endpoint: "https://network.example.com",
  apiKey: process.env.QXPARALLEL_API_KEY,
});

await network.connect();
await network.send("skill:event", { message: "Hello from Node.js" });

const response = await network.request("skill:status", {});
console.log(response);

network.close();
```

### TypeScript

```typescript
import { QXNetwork, QXResponse } from "qxparallel-network";

const network = new QXNetwork({
  endpoint: "https://network.example.com",
  apiKey: process.env.QXPARALLEL_API_KEY,
});

await network.connect();
await network.send("skill:event", { message: "Hello from TypeScript" });

const response: QXResponse = await network.request("skill:status", {});
console.log(response);

network.close();
```

### WebSocket (language-neutral)

When a native SDK is unavailable, applications may connect using a standard WebSocket client:

```text
wss://network.example.com
```

Use JSON messages with the shape:

```json
{
  "type": "skill:event",
  "payload": {
    "message": "Hello"
  }
}
```

Do not expose private API keys in browser applications. For web deployments, use a short-lived token or a trusted backend proxy.

## Configuration

| Setting | Description | Example |
|---|---|---|
| `endpoint` | Network server URL | `wss://network.example.com` |
| `apiKey` | Credential for the network | `YOUR_API_KEY` |
| `timeout` | Request timeout | `30 seconds` |
| `autoReconnect` | Reconnect after a connection loss | `true` |

## Contributing

Contributions are welcome. Please:

1. Open or review an issue.
2. Fork the repository.
3. Create a focused feature branch.
4. Add tests and documentation for network behavior.
5. Open a pull request against `main`.

Before submitting, avoid committing API keys, credentials, private endpoints, or local environment files.

## License

Licensed under the [Apache License 2.0](LICENSE).
