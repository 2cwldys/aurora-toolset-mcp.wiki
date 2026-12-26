<img src="images/header-Setup.svg" alt="Setup: Install it and connect it to Claude" width="100%">

**On this page:** [By hand, or for Claude Desktop](#by-hand-or-for-claude-desktop) · [If the game isn't found](#if-the-game-isnt-found) · [Making your own tilesets](#making-your-own-tilesets) · [The preview page](#the-preview-page) · [A painter, natural voices, a second toolset](#a-painter-natural-voices-a-second-toolset) · [Sharper textures](#sharper-textures) · [The original game's scripts, to search](#the-original-games-scripts-to-search) · [CEP and other custom content](#cep-and-other-custom-content)

---

Windows, 64-bit, with Neverwinter Nights: Enhanced Edition. Everything else is in this repository, Python included. No internet
or administrator rights needed.

1. Run `setup.cmd`. It builds `runtime\` in this folder and looks for your game.
2. Run `connect.cmd` to add it to Claude Code, then start a new Claude session. `connect.cmd --remove` takes it out.
3. Optional: `test.cmd` runs the tests. They use a pretend toolset.

**Without Claude:** [the local agent](Local-agent) runs on your own computer. **On Linux:** see [Linux](Linux).

If you move this folder, run `setup.cmd` again, then `connect.cmd --remove` and `connect.cmd`.

## By hand, or for Claude Desktop
Settings > Developer > Edit Config, then restart it:

```json
{
  "mcpServers": {
    "aurora": {
      "command": "C:\\path\\to\\aurora-toolset-mcp\\runtime\\python.exe",
      "args": ["C:\\path\\to\\aurora-toolset-mcp\\aurora_mcp\\aurora_mcp.py"]
    }
  }
}
```

## If the game isn't found
It looks where Steam, GOG or Beamdog told Windows they put it, on any drive, then in the usual places. Documents in OneDrive is handled. If that doesn't help, `setup.cmd` asks you. If the free program
[Everything](https://www.voidtools.com) runs and its command line tool [`es.exe`](https://github.com/2cwldys/aurora-toolset-mcp/tree/main/submodules) is there, you can also let it look.

You can write the folders into `settings.txt` yourself, beside `setup.cmd`:

```text
game folder: D:\Games\Neverwinter Nights
user folder: E:\Documents\Neverwinter Nights
```

The first one holds `bin` and `data`, the second one `modules` and `hak`. Only you can set them, the agent can't.

Or set these as Windows environment variables, or in an `env` block beside `args`. They come before everything else:

- `NWN_ROOT`: the game folder
- `NWN_HOME`: the user folder
- `AURORA_TOOLSET`: full path of `nwtoolset.exe`

In the toolset's options, keep the built-in script editor.

## Making your own tilesets
Optional. The [tile maker](https://github.com/2cwldys/aurora-toolset-mcp/tree/main/nwntilemaker) by Gryphoth needs two programs that are not in this repository, and internet once:

1. Install [Node.js](https://nodejs.org) 22 or later and [Blender](https://www.blender.org) 4.2 or later.
2. Run `nwntilemaker\setup.cmd`. It gets its packages, looks for Blender and your game, and runs its tests.
3. To let the agent model buildings by itself, set up one of the two Blender tools in [submodules](https://github.com/2cwldys/aurora-toolset-mcp/tree/main/submodules).
   They work without the folders here being filled.

Then ask: `Make a tileset of a desert town with two houses and a well, and add it to this module.`

## The preview page
Nothing to do. If [Node.js](https://nodejs.org) 18 or later is there, the page runs on it, otherwise on the Python of this folder. Both do the same.
Any browser of the last years shows it.

## A painter, natural voices, a second toolset
Optional: three programs of other people, each fetched once after your yes. Your agent offers the first two by itself where they help, or you double-click their scripts in [tools](https://github.com/2cwldys/aurora-toolset-mcp/tree/main/tools): `install_pictures.cmd` (Stable Diffusion, 5.3 or 7.2 GB; it is in `local_agent`, too), `install_voices.cmd` (379 MB)
and `install_moonglow.cmd` (63 MB).

## Sharper textures
Optional: run `upscaler\setup.cmd` once. It downloads about 90 MB into its own folder. On Linux: `upscaler/setup.sh`. More: [upscaler](https://github.com/2cwldys/aurora-toolset-mcp/tree/main/upscaler).

## The original game's scripts, to search
Optional, for scripters: `git submodule update --init --depth 1 submodules/NWNEEGameData submodules/nwscript_utility_scripts`.
The agent can then look up how the original game does something. What the makers of the Moonglow toolset found out about the game comes with `submodules/moonglow-toolset`, about 60 MB. For a server with NWNX: `submodules/nwnx`. More, and whose work it is: [submodules](https://github.com/2cwldys/aurora-toolset-mcp/tree/main/submodules).

## CEP and other custom content
Download and extract it yourself, then ask:
`Install the CEP from C:\Downloads\CEP and add it to this module, using the hak order in its readme: <paste the order>.`
Files are copied without overwriting anything, added in Module Properties > Custom Content, and the order is checked.

<br>

<div align="center">

🏠 [Home](Home)  ·  [Using it](Using-it) ➡️

</div>
