<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/wordmark-dark.svg">
    <img src="assets/readme/wordmark.svg" alt="UnrealEngine Bridge" width="480">
  </picture>
</p>

# Claude Code, inside your Unreal editor.

UnrealEngine Bridge lets Claude see your viewport, light your scene, place objects on the ground and run editor Python.

<br>

<a href="#01-set-it-up"><img src="assets/readme/set-it-up.svg" alt="Set it up" height="64"></a>

<sub>v0.4.0 · Unreal Engine 5.8 · Python 3.11 or newer<br>Works beside Epic's own Unreal MCP.</sub>

<br>

> [!WARNING]
> **Claude can run Python in your editor.** Save your work first, and use this only on a computer you trust. Its local ports have no password, so never open them to a network. [Read the security notes](SECURITY.md).

<br>

| Go to | When you want to |
|:---|:---|
| **[01 Set it up](#01-set-it-up)** | Connect Claude to Unreal |
| **[02 What you can ask](#02-what-you-can-ask)** | See what you can ask for |
| **[03 When you get stuck](#03-when-you-get-stuck)** | Fix something that isn't working |
| **[04 Reference](#04-reference)** | Read the tool list, design and license |

<img src="assets/readme/section-1.svg" alt="Section 1 of 4" width="100%" height="80">

## 01 Set it up

**1. Install the bridge**

```bash
git clone https://github.com/JosephOIbrahim/UnrealEngine_Bridge.git
cd UnrealEngine_Bridge
pip install -e .
```

<br>

**2. Open the project in Unreal**

Open `UnrealEngine_Bridge.uproject`. In the Output Log, look for **Remote Control Web Server started**.

<br>

**3. Start Epic's server**

In Unreal's console, run:

```text
ModelContextProtocol.StartServer
```

<br>

**4. Connect Claude**

Open the same folder in Claude Code. The included [`.mcp.json`](.mcp.json) sets up both servers.

<br>

**5. Check it**

Ask Claude:

> Run ue_preflight and tell me if anything is blocked.

<br>

<details>
<summary><strong>Use it in another project, or in Unreal 5.7</strong></summary>

<br>

**Another project:** copy [`.mcp.json`](.mcp.json) into that project, and turn on Unreal's Remote Control API plugin there. On 5.8, also copy the settings in [`DefaultRemoteControl.ini`](Config/DefaultRemoteControl.ini). Without them, Unreal refuses every call. For Epic's server, turn on the `ModelContextProtocol` and `AllToolsets` plugins as well. Then restart the editor.

**Unreal 5.7:** Epic's server doesn't exist there. Set `UE_MCP_PROFILE` to `full` so the bridge handles the basics too:

```json
"unreal": { "command": "python", "args": ["-m", "ue_mcp.mcp_server"], "env": { "UE_MCP_PROFILE": "full" } }
```

The included project and plugins target 5.8.

</details>

<img src="assets/readme/section-2.svg" alt="Section 2 of 4" width="100%" height="80">

## 02 What you can ask

> Set golden hour and snap the crates to the terrain.

<br>

| You want to | Who does it |
|:---|:---|
| **Light a scene by mood or time of day** | This bridge |
| **Have Claude look at the viewport** | This bridge |
| **Place objects on slopes and surfaces** | This bridge |
| **Run Python or console commands** | This bridge |
| **Edit a level as open X3D text** | This bridge |
| **Spawn actors, edit Blueprints, use Sequencer** | Epic's server |

<br>

```mermaid
flowchart TD
    accTitle: How a request reaches Unreal
    accDescr: You ask Claude Code. Claude picks a bridge tool. The bridge checks the request and sends it to Unreal. You see the result in the editor.
    A["You ask<br/>Claude"] --> B["Bridge tool<br/>picked"]
    B --> C["Request<br/>checked"]
    C --> D["Unreal<br/>updated"]
    D --> E["You see it<br/>in the editor"]
    classDef default fill:#CFCFCF,stroke:#0A0A0A,stroke-width:1.5px,color:#0A0A0A
    classDef software fill:#FF7759,stroke:#0A0A0A,stroke-width:2.5px,color:#0A0A0A
    class B,C,D software
    linkStyle default stroke:#808080,stroke-width:2px
```

<sub>Orange is Claude and the bridge. Gray is you.</sub>

<br>

**25 tools are on by default.** Another 36 overlap with Epic's and stay off until you ask for them.

**[See every tool](docs/guide.md#whats-mounted-by-default-the-core-25)**

<img src="assets/readme/section-3.svg" alt="Section 3 of 4" width="100%" height="80">

## 03 When you get stuck

| What you see | Try this first |
|:---|:---|
| **Claude says it's connected, but tools fail** | Ask Claude to run `ue_preflight`. It names the cause and the fix |
| **"Not allowed by remote control settings"** | Set `bAllowAnyRemoteFunctionCall=True` in `Config/DefaultRemoteControl.ini`, then restart the editor |
| **Can't reach Unreal** | Check that the Remote Control API plugin is on and the editor is open |
| **No spawn or Blueprint tools** | Start Epic's server, or set `UE_MCP_PROFILE` to `full` |

**[Report a bug](https://github.com/JosephOIbrahim/UnrealEngine_Bridge/issues)**

<img src="assets/readme/section-4.svg" alt="Section 4 of 4" width="100%" height="80">

## 04 Reference

| Page | What it holds |
|:---|:---|
| **[Full guide](docs/guide.md)** | Every tool, the design, X3D details and how to add a tool |
| **[Compared with Epic's tools](docs/EPIC_MCP_MATRIX.md)** | Tool by tool, who does what |
| **[Security](SECURITY.md)** | What is exposed, and how to report a problem |
| **[Changelog](CHANGELOG.md)** | What changed in each version |

<br>

### License

[MIT](LICENSE). © 2026 Joseph Ibrahim.
