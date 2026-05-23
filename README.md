# Hi, I'm Badran 👋

Senior software engineer based in **Lahore, Pakistan**. I mostly work on
**Unity** game development, **Snap Lens Studio** filter marketing, and AR/VR
side projects. A lot of what's on this profile is glue tooling — things that
trim the boring half-hour out of someone else's day.

## What I'm working on right now

### 🎮 [`com.unity.ide.antigravity`](https://github.com/BadranRaza/com.unity.ide.antigravity)

Unity Editor integration for **Google Antigravity IDE**, the VS Code-based
code editor in the Antigravity product line.

When Google split Antigravity at I/O 2026 (May 19, 2026) into a standalone
agent app and a separate IDE, every existing community package suddenly
started routing Unity script opens to the agent app — which has no editor
surface. This package fixes the detection by reading
`resources/app/package.json` and only accepting installs whose product name
is exactly `Antigravity IDE`.

**MIT licensed · Unity 2019.4+ · Windows, macOS, Linux.**

→ [Deep-dive on what changed and how the fix works](https://github.com/BadranRaza/com.unity.ide.antigravity/blob/master/Documentation~/antigravity-2-0-fix.md)

### 🤖 [`AnkleBreaker-Studio/unity-mcp-plugin`](https://github.com/AnkleBreaker-Studio/unity-mcp-plugin)

Unity Editor bridge for AI-assisted game development. Lets Claude, Cursor and
any MCP-compatible AI control the Unity Editor through 268 tools — scenes,
GameObjects, components, builds, profiling, Shader Graph, Amplify Shader
Editor, terrain, physics, NavMesh and more. Free and open source.

### 🐳 [`n8n-self-hosted`](https://github.com/BadranRaza/n8n-self-hosted)

One-click self-hosted **n8n** automation setup with Docker and ngrok, tuned
for Windows. Spin up a personal automation server in a couple of minutes
without renting a VPS.

### 🧹 [`Mac-Cleaner`](https://github.com/BadranRaza/Mac-Cleaner)

A small Mac cleaner aimed specifically at Unity developers — finds and
removes the `Library/`, `obj/`, build caches and Xcode derived data that
silently eat 100+ GB on Unity dev machines.

## Stack I use most

- **Engines / runtimes:** Unity, Lens Studio
- **Languages:** C#, TypeScript, Python
- **Tooling:** Docker, GitHub Actions, n8n, Claude / MCP-based AI agents
- **Platforms:** Windows, macOS, Linux, iOS, Android, WebGL

## Talk to me

- 💬 Open an issue on any of my repos — it's the fastest way to reach me
- 💼 LinkedIn: search "Badran Raza" — Senior Game Developer based in Lahore
- 📧 Drop me a line via my GitHub profile

If you're a Unity dev hitting the "wait, why is the Antigravity agent app
opening my C# scripts" bug after Google I/O 2026, the
[Antigravity IDE Editor package](https://github.com/BadranRaza/com.unity.ide.antigravity)
is what you want — and a ⭐ helps other devs find it.
