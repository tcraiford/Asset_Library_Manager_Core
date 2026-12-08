# Asset Library Manager

A desktop tool that publishes 3D models and their textures to a shared library, then imports them into Maya, 3ds Max, or Unreal Engine. It controls the running applications over local sockets. In use at two studios.

**[Walkthrough video](https://youtu.be/HVFGAgcMCXw)** · **[Project write-up](https://taylorraiford.com/asset-library-manager/)**

## The problem

Artists on fast-moving projects saved models in different places, or never put them on the server. Moved files broke texture references, and others lost time searching for or remaking assets. This tool gives every asset one predictable home.

## Features

- **One-step publishing:** exports the selection from Maya or 3ds Max as FBX and a native scene file, with a thumbnail
- **Texture collection:** copies textures into the asset folder and repoints materials to them
- **Versioning:** archives previous model versions and keeps one backup generation of textures
- **Safe imports:** brings a copy into your scene, so the published file isn't opened directly
- **Unreal material rebuild:** imports the mesh and builds material instances from a JSON texture map
- **Activity log:** records publishes and pulls in SQLite, searchable by artist or asset

## How it works

| Application | Connection |
| --- | --- |
| Maya | TCP client to Maya's `commandPort` (port 7002) |
| 3ds Max | TCP client to a custom non-blocking listener (port 4004) |
| Unreal Engine | Epic's Python remote execution module |

## Engineering challenges

- **Silent failures:** commands sent over a socket could fail with no error. I developed logic inside each application first, then adapted it into external commands.
- **Multi-line code in Maya:** loops and conditionals were unreliable to send as strings. The tool copies a script file into Maya and calls its methods over the socket.
- **Frozen viewport in 3ds Max:** a blocking server locked the UI. A non-blocking socket polled by a Qt timer every 100 ms fixed it.
- **Null bytes:** Maya pads responses with them, which broke string comparisons until stripped.
- **Texture name collisions:** the 3ds Max exporter compares file hashes to tell identical textures from different files with the same name.

## Setup

1. Install Python and PySide6 (`pip install PySide6`).
2. Copy `Settings/settings.example.ini` to `Settings/settings.ini` and set `library_dir`.
3. Open the connection for your application:
   - **Maya:** run `DCC_PortOpenScripts/Maya_Port_Open.py` in the Script Editor (Python tab).
   - **3ds Max:** run `DCC_PortOpenScripts/Max_Port_Open.py` as a Python script.
4. Run `python asset_library.py`.

### Unreal Engine (optional)

1. Enable **Python Editor Script Plugin**, and turn on **Remote Execution** in the Python project settings.
2. Copy `remote_execution.py` from `Engine/Plugins/Experimental/PythonScriptPlugin/Content/Python` in your Unreal install to this project's root.
3. Create a master material at `/Game/Assets/M_AssetLibrary_Master` with texture parameters `BaseColor`, `Normal`, `Roughness`, `Metallic`, and `AO`, each with a matching static switch such as `Use_Normal_Map`.

## Project layout

| Path | Purpose |
| --- | --- |
| `asset_library.py` | PySide6 interface, publishing, versioning, logging |
| `Classes/` | Maya, 3ds Max, and Unreal clients; dependency check |
| `DCC_Scripts/` | Export and texture logic run inside Maya and 3ds Max |
| `DCC_PortOpenScripts/` | Scripts that open and close connections |
| `Settings/` | Library path, folder template, placeholder thumbnail |

## Known limitations

- The admin password is a hardcoded placeholder.
- Socket error handling is functional but not exhaustive.
- Hash-based texture comparison is not yet in the Maya exporter.

## Built with

Python, PySide6, SQLite, TCP sockets, `maya.cmds`, `pymxs`, Unreal Python API
