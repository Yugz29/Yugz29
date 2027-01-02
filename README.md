Code that runs locally, data that stays on the machine.  
Most of my projects start from an everyday need and run on my Mac.  
A lot of them are experiments, I try an idea and keep what holds up.

---

## Side projects

### Pulse Watch · *private*

Apple Watch app to approve Claude Code requests without being at the Mac.  
A PermissionRequest hook hands the request to a Node.js bridge on the Mac, and the watch answers over the local network. Pairing with a 6-digit code, end-to-end encryption (X25519, AES-GCM).

`Swift` · `watchOS` · `Node.js`

### [LinkNote](https://github.com/Yugz29/LinkNote)

Mac app that gathers my links and keeps a copy of every GitHub repo, even if the link goes dead.  
Safari extension, macOS share extension for X or Instagram, import of starred repos from GitHub, and an iPhone shortcut through iCloud Drive. SwiftData, on-device translation, and an MCP server through which my AI agents suggest how to file each link before I approve.

`Swift` · `SwiftUI` · `SwiftData` · `Safari Extension` · `Python` · `MCP`

### [Ankou](https://github.com/Yugz29/Ankou)

macOS app to monitor, clean up and secure my Mac, from memory all the way to the network.  
Memory and processes, cache cleanup that always goes through the Trash, everything that launches on its own at startup, devices on the local network and a 3D globe of every app's connections. Metal rendering, menu bar, and an MCP server that Pulse reads.

`Swift` · `SwiftUI` · `Metal` · `Python` · `MCP`

### [Yzù](https://github.com/Yugz29/Yzu)

Mac and iPhone app to follow and control my Bambu Lab A1 3D printer.  
3D view of the layers, live or from a G-code file, printer camera, pause, speed and light, notifications and a widget. Swift engine, MQTT and FTPS over the local network, SceneKit rendering.

`Swift` · `SwiftUI` · `SceneKit` · `MQTT` · `WidgetKit` · `iOS`

### Pulse · *private*

My assistant on the Mac. It follows my day, tells me what is waiting for me, answers by voice and runs the house with my approval.  
A Python core observes without any model (apps, terminal, Git, coding agents, GitHub, calendar) and encrypts its trace with SQLCipher. The SwiftUI app lives in the notch. Hermes is the brain inside a sandbox, every way out asks for Touch ID, the voice runs locally with MLX, the house goes through Home Assistant, and the memory is shared by all my AI agents over MCP.

`Python` · `Swift` · `SwiftUI` · `SQLCipher` · `MLX` · `MCP`

### [Cortex](https://github.com/Yugz29/Cortex)

Desktop app that scores the risk of every code file and shows the project as a graph, all the way to virtual reality on the Quest 3.  
Electron and React, analysis of TypeScript, Python and Swift, Git churn, security scan, built-in editor, history in SQLite and a WebXR client in Three.js.

`TypeScript` · `React` · `Electron` · `Three.js` · `WebXR` · `SQLite`

### [DevNote](https://github.com/Yugz29/DevNote)

Web app to keep docs, code snippets and TODOs in one place, project by project.  
Block editor with Mermaid and PDF export, kanban TODOs, global search, API tokens and a Python client. Django REST on one side, React with Vite on the other.

`Python` · `Django` · `React` · `Vite` · `SQLite`

---

[Portfolio](https://yugz29.github.io/yannduzelier/) · Rennes, France
