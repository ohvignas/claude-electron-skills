# Native Node Modules & ASAR — API reference (Electron 42)

Source: https://www.electronjs.org/docs/latest/tutorial/using-native-node-modules, https://www.electronjs.org/docs/latest/tutorial/asar-archives, https://www.electronjs.org/docs/latest/api/process (`process.resourcesPath`), https://www.electronjs.org/docs/latest/api/app (`app.getAppPath`), https://github.com/electron/rebuild, https://www.electronforge.io/config/plugins/auto-unpack-natives — pinned to Electron 42.

## ABI / `NODE_MODULE_VERSION` explainer

Native addons are C/C++ compiled to a `.node` binary that `dlopen`s against the embedding runtime's ABI. Electron embeds Node but links Chromium's **BoringSSL** (not OpenSSL) and a different V8, so its ABI differs from the system `node`. A `.node` built for one ABI cannot load in the other.

| Concept | Identifier | Notes |
|---|---|---|
| Runtime ABI number | `process.versions.modules` | The `NODE_MODULE_VERSION`. **Run it in both `node` and Electron** — different numbers ⇒ rebuild required. |
| Error on mismatch | `Error: The module '…​.node' was compiled against a different Node.js version using NODE_MODULE_VERSION $XYZ. This version of Node.js requires NODE_MODULE_VERSION $ABC.` | `$XYZ` = what the binary was built for; `$ABC` = what the current runtime wants. |
| dlopen failure code | `ERR_DLOPEN_FAILED` | Thrown by `process.dlopen` / `require()` when the `.node` can't load (wrong ABI, missing symbol, wrong arch). |
| Windows symbol error | `Module did not self-register` / `The specified procedure could not be found` | Caused by missing delay-load hook (see `win_delay_load_hook`). |
| ABI-stable alternative | **N-API** / `node-addon-api` | Compiled against the stable Node-API, not the V8 ABI — a single prebuild can run across Node *and* Electron versions, often avoiding any rebuild. |
| Headers source | `https://electronjs.org/headers` | Electron's gyp headers; used as `disturl` when building manually. |

### Manual build environment (when not using `electron-rebuild`)
```bash
# npm-driven rebuild against Electron's ABI
export npm_config_target=<electronVersion>          # e.g. 42.3.2
export npm_config_arch=x64
export npm_config_target_arch=x64
export npm_config_disturl=https://electronjs.org/headers
export npm_config_runtime=electron
export npm_config_build_from_source=true
HOME=~/.electron-gyp npm install

# direct node-gyp
HOME=~/.electron-gyp node-gyp rebuild --target=<ver> --arch=x64 \
  --dist-url=https://electronjs.org/headers

# custom Electron build (use your own node headers)
npm rebuild --nodedir=/path/to/src/out/Default/gen/node_headers
```

### Windows: `win_delay_load_hook`
In the module's `binding.gyp`, keep `'win_delay_load_hook': 'true'`. Electron 4.x+ exports Node symbols from `electron.exe`, not `node.dll`; the delay-load hook redirects references at load time. Link against **Electron's** `node.lib` (not system Node's) and pass `/DELAYLOAD:node.exe`.

## Rebuild tools

| Tool | Form | Usage |
|---|---|---|
| `@electron/rebuild` | npm package | `npm install --save-dev @electron/rebuild`. Successor to the old `electron-rebuild` package; the **CLI binary is still `electron-rebuild`**. |
| `electron-rebuild` | CLI | `npx electron-rebuild` (POSIX) / `.\node_modules\.bin\electron-rebuild.cmd` (Windows). Rebuilds every native module in `node_modules` against the installed Electron. |
| `rebuild()` | programmatic API | `import { rebuild } from '@electron/rebuild'` → `rebuild({ buildPath, electronVersion })` returns a `Promise`. |
| Electron Forge | auto | Rebuilds native modules automatically during `start` (dev) and `package`/`make` (distribution) — no manual step. |
| `@electron-forge/plugin-auto-unpack-natives` | Forge plugin | Auto-adds all native `node_modules` to `asar.unpack` so binaries land in `app.asar.unpacked`. Requires `packagerConfig.asar: true`. |
| electron-builder | auto | Rebuilds native deps automatically at package time; combine with `asarUnpack` for the binaries. |

### `electron-rebuild` CLI flags
| Flag | Meaning |
|---|---|
| `-v, --version <ver>` | Electron version to build against (defaults to the installed `electron`). |
| `-f, --force` | Force rebuild even if a module looks up-to-date. |
| `-o, --only <list>` | Only build the comma-separated module(s). |
| `-w, --which-module <list>` | Build a specific module / comma-separated list. |
| `-m, --module-dir <path>` | Path to the `node_modules` directory to rebuild. |
| `-a, --arch <arch>` | Override target architecture (e.g. `arm64`, `x64`). |
| `-p, --parallel` | Rebuild modules in parallel. |
| `-t, --types <list>` | Dependency types to rebuild: `prod`, `dev`, `optional`. |
| `--build-from-source` | Skip prebuild download; compile from source. |
| `--use-electron-clang` | Use the clang executable Electron itself used. |

### `rebuild()` options
| Option | Type | Purpose |
|---|---|---|
| `buildPath` | `string` | Absolute path to your app's directory (e.g. `import.meta.dirname`). |
| `electronVersion` | `string` | Electron version to rebuild for. |
| `arch` | `string` | Override system architecture. |
| `onlyModules` | `string[]` | Rebuild ONLY these module names. |
| `force` | `boolean` | Force rebuild regardless of current build state. |

```js
import { rebuild } from '@electron/rebuild'
await rebuild({ buildPath: import.meta.dirname, electronVersion: '42.3.2' })
```

### Prebuilt-binary pitfalls
| Tool | Pitfall | Fix |
|---|---|---|
| `prebuild-install` | Default runtime is **node** — downloads a Node-ABI `.node` that crashes under Electron. | Run with `--runtime electron --target <electronVersion> --dist-url https://electronjs.org/headers`, or `--build-from-source`. |
| `prebuild` | Omit `--build-from-source` to use precompiled Electron binaries. | Ensure an Electron build exists, else it falls back to Node-ABI. |
| `node-pre-gyp` | No Electron-specific binary published. | Pass `--build-from-source` or set `npm_config_build_from_source=true`. |

## ASAR archives

`asar` (Atom Shell Archive) is "a simple extensive archive format designed for Electron apps." Packing the app into `app.asar` mitigates long-path issues on Windows, speeds up `require`, and conceals source from cursory inspection. Electron patches Node's `fs` so `app.asar` behaves as a virtual directory.

### `asar` CLI (`npm install -g @electron/asar`)
| Command | Effect |
|---|---|
| `asar pack <app> <out.asar>` | Pack a directory into an archive. |
| `asar pack app app.asar --unpack *.node` | Pack but leave matched files on disk in `app.asar.unpacked`. |
| `asar list /path/to/example.asar` | List archive contents. |
| `asar extract <archive> <dir>` | Extract the archive to a directory. |

### What works when reading from `app.asar`
| API | Status |
|---|---|
| `require('./mod')` | ✅ loads JS modules from inside the archive. |
| `fs.readFile` / `fs.readFileSync` / `fs.readdirSync` | ✅ via Electron's fs patches. |
| `BrowserWindow.loadURL('file:///…/app.asar/index.html')` / `<img src>` | ✅ `file:` protocol treats the archive as a directory. |
| `fs.stat` & friends | ⚠️ returns a `Stats` object **generated by guessing** (files don't physically exist). |
| any **write** API (`fs.writeFile`, etc.) | ❌ archives are read-only. |
| `cwd` option of `child_process` | ❌ can't set an asar path as working directory. |

### APIs that need the file UNPACKED (`app.asar.unpacked`)
| API | Why |
|---|---|
| `process.dlopen` (i.e. `require()` of a native `.node`) | Can't `dlopen` a binary that lives inside the archive. |
| `child_process.execFile` / `execFileSync` | Only `execFile` works on a binary inside asar; `exec`/`spawn` take command strings, not paths — unpack the binary to be safe. |
| `fs.open` / `fs.openSync` | File-descriptor APIs require a real file on disk. |

### Unpack options by tool
| Tool | Option | Example |
|---|---|---|
| `asar` CLI | `--unpack <glob>` / `--unpack-dir <glob>` | `asar pack app app.asar --unpack *.node` |
| electron-builder | `asar` (`boolean \| object`, default `true`) | `"asar": true` |
| electron-builder | `asarUnpack` (`string[]` of globs) | `"asarUnpack": ["**/*.node", "**/node_modules/sharp/**"]` |
| Electron Forge / Packager | `packagerConfig.asar` (`true \| object`) | `asar: true` |
| Electron Forge | `@electron-forge/plugin-auto-unpack-natives` | auto-unpacks all native modules; needs `packagerConfig.asar: true`. |

Unpacked files materialize in an `app.asar.unpacked/` folder **next to** `app.asar`; both must ship together.

### Locating files at runtime
| Identifier | Returns |
|---|---|
| `app.getAppPath()` | The current application directory — the path to `app.asar` (or the app folder when asar is disabled). |
| `process.resourcesPath` | A `string` path to the app's `resources` directory (contains `app.asar` and `app.asar.unpacked`). |
| pattern | `app.getAppPath().replace('app.asar', 'app.asar.unpacked')` resolves an unpacked binary's real path. |

```js
const path = require('node:path')
const { app } = require('electron')
// Path to an unpacked native binary inside a packaged app:
const binDir = path.join(app.getAppPath().replace('app.asar', 'app.asar.unpacked'),
                         'node_modules', 'my-native-mod', 'build', 'Release')
```

### Disabling / bypassing asar
| Mechanism | Effect |
|---|---|
| `require('original-fs')` | An `fs` clone with **no** asar support — reads the raw `app.asar` file itself. |
| `process.noAsar = true` | Disables asar support in the standard `fs` module. |
| electron-builder `"asar": false` | Ship a plain app directory instead of an archive. |
