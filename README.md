# TikTok Web — custom bytecode VM signing

TikTok signs every `/api/*` call with **`X-Gnarly`** — a fresh ~332-char token minted client-side inside a **custom bytecode VM** that runs numeric instruction arrays, decodes its own strings through a positional substitution cipher, and `eval`s fragments of its own interpreter source back into memory at runtime. The sharpest surprise: the whole signing pipeline is fully client-computed and observable at the network boundary, so the deepest obfuscation in the batch is a **cost-raiser, not a trust boundary** — enforcement lives server-side. We extracted the 98,961-byte VM program, live-traced 20,000+ dispatches, recovered the nonce generator, and then **minted real `X-Gnarly` values in-sandbox** with zero TikTok interaction.

## At a Glance

| Field | Value |
| --- | --- |
| **Read** | ✅ String table (1,913 entries) + collector deobfuscated; VM bytecode extracted (98,961 bytes) |
| **Tamper** | ✅ Minted `X-Gnarly` locally in faithful runner (332 chars → 249 bytes, distinct per request) |
| **Mint** | ✅ `X-Gnarly` + `X-Bogus` minted in-sandbox; `msToken`/`ttwid` tails stay opaque RC4/XOR |
| **Verdict** | ⚪ All `/api/*` calls fulfilled to a local receiver — **no access decision observed** |
| **Proof model** | Client-computed signature over (device fingerprint + fresh nonce), validated server-side |
| **Reviewed grade** | **9** (nine-patch: extraction + trace + faithful runner running together) |
| **Resistance to determined RE** | **~65–70** (up from initial 55–60 after live trace) |
| **Scope** | Authorized, public-asset analysis; all telemetry fulfilled locally, nothing forwarded |
| **Atlas** | [dfp-redteam-index](https://github.com/JWally/dfp-redteam-index) · [dossier 05 — in-house platform stacks](https://github.com/JWally/dfp-redteam-index/blob/main/dossiers/05-in-house-platform-stacks.md) · [Integration & API shapes](https://github.com/JWally/dfp-redteam-index/blob/main/guides/INTEGRATION_AND_API_SHAPES.md) · [Quirks & novelties](https://github.com/JWally/dfp-redteam-index/blob/main/guides/QUIRKS_AND_NOVELTIES.md) · [Proof models & crypto](https://github.com/JWally/dfp-redteam-index/blob/main/guides/PROOF_MODELS_AND_CRYPTO.md) |

## How It Works & Integrates

TikTok attaches a small family of client-computed tokens to each request:

- **`msToken`** — 160-char base64url (~120 bytes opaque, RC4/XOR layer).
- **`X-Gnarly`** — the current main web signature, ~332 base64url chars → 249 bytes, fresh per request.
- **`X-Bogus`** — legacy 16-char signature, now a `1` stub on the webapp (superseded).
- **`X-Argon2` / `__ac_signature`** — legacy/alternate signature params referenced in the probe scripts alongside `X-Bogus`/`msToken`; present in the token inventory, not confirmed live-minted this run.
- **`ttwid`** — versioned device cookie: `1|<base64url 32B device-id>|<unix-ts>|<64-hex keyed signature>`.

The compute stack interleaves **four** layers — three of collection/signing, one of active network probing:

1. **`webmssdk_ex.js` — collector & string table.** A `k[...]` table with 4,817 distinct references, decoded through a positional substitution cipher (52-char custom alphabet → `a-zA-Z`, non-alphabet chars pass through) yielding base64 text decoded with `atob` at use sites.
2. **`webmssdk.js` — the signature VM.** A custom bytecode interpreter over numeric instruction arrays. Readers `J(n)`/`L(n)`/`K(n)` pull 16/8/24-bit values from a Uint8Array `O`; the XOR string decoder is `m(n,t)` (UTF-8 decode → repeat-key XOR); an **RC4 block lives at byte 12859** (256-byte KSA/PRGA). Opcodes dispatch out of a `C[]` handler table running the full repertoire (calls, control flow, member access, `Object.defineProperty`, bit ops). Frames chain via `n.o` so the bytecode can recurse/isolate.
3. **The runtime state machine.** Registers map into a numeric table holding `msToken`, `ttwid`, `tt_webid`, `fetchSignTime`, `exBundleProof`, `bogusIndex`, `msNewTokenList`, `WEBGL` — the exact inputs the signing code reads and updates.
4. **The network side-channel layer.** `webmssdk.js`/`_ex.js` open a **WebRTC STUN probe** — `new RTCPeerConnection({iceServers:[{urls:"stun:stun.l.google.com:19302"}]})`, `createDataChannel("")`, `createOffer()`, then regex-scrape `onicecandidate` for `/([0-9]{1,3}(\.[0-9]{1,3}){3}|[a-f0-9]{1,4}(:[a-f0-9]{1,4}){7})/` — a **local/STUN-reflexive IP harvest** with a 500 ms `setTimeout` fallback, gated only by a `vivobrowser` UA check (`indexOf("vivobrowser")>0 → n.A[4]=void 0`). `createOffer` is a first-class `k`-table entry (`k[1192]`), so this is a designed feature, not incidental. Telemetry rides `navigator.sendBeacon` (`if(n.transport.useBeacon){…navigator.sendBeacon(t,r)…}`, `pns-core.js` `flushWithBeacon()`), wired to `visibilitychange`/`pagehide`/`pageshow` so the flush survives unload — a distinct exfil path from the in-page fetch.

The **PNS (privacy-protection) fetch wrapper** (`tiktok_privacy_protection_framework/.../core.js`, `globalName=__PNS_RUNTIME__`) is what attaches `X-Gnarly` to the outbound request — in-page, so disabling the service worker does **not** remove it. `X-Gnarly` is not a literal string in any of the 103 saved bundles (case-insensitive grep for `gnarly/narly/X-` returned zero hits); it is assembled at runtime from decoded fragments. `pns-loader.js` also ships a **built-in bypass list** — `Mt=["127.0.0.1","localhost"]` and `zt=["is_test_only=1","slardar_heatmap"]` — the wrapper explicitly skips localhost and test-only/heatmap URLs, plus a named `PUMBAA_FREQ` rate-limit knob for the beacon path.

**Server API shape:** the vendor's backend exposes only the *validation* of a client-minted signature — it withholds the bytecode-derived secret that validates the `ttwid` 64-hex keyed-hash tail and the fully decoded 248-byte `X-Gnarly` body. The proof model is: the client proves it did work by producing a per-request, nonce-bearing signature; the server validates it. Enforcement is server-side rejection of bad signatures.

## How We Took It Apart

Layered extraction + live instrumentation, not a black-box fingerprint bypass.

- **Probe.** Chromium with `--host-resolver-rules` DNS override loads the real `www.tiktok.com`, capturing every outbound request and saving ~103 webpack bundles. All API calls fulfilled locally.
- **String table cracked.** `webmssdk_ex.js` ships a 1,913-entry `k` table; the decoder is `k[...].map(A => A.split("").map(c => custom.indexOf(c) ...))` — the positional cipher above. Full plaintext table recovered to `artifacts/deob/k-table.txt`; verified decodes include `k[688]→"string"`, `k[629]→"getItem"`, `k[862]→"charCodeAt"`, `k[1219]→"call"`, `k[1439]→"function"`. Deobfuscated collector at `artifacts/deob/webmssdk_ex.deob.js`.
- **VM bytecode extracted.** The program lives as `O = dwInfl.dwAbA(R("1J13…"))` → 69.5 KB base64 → 52 KB → **98,961 bytes of actual bytecode** (`artifacts/deob/vm-bytecode.bin`). The `C` dispatch table lives at `webmssdk.js` bytes 5556..154390 — **365 handlers**, corrected up from an earlier static undercount of 81 (the live trace shows opcodes 0..362 actually dispatched).
- **Self-hosting interpreter.** The T-table (1,272 entries) contains base64 fragments of the VM's **own interpreter source** (`function J(n){return O[n.u++]<<8|…}`, the `C[3]` bit-op splice `e[u+2]=(3&c[2])<<6|c[3]`), decoded + `eval`'d at runtime — an anti-static-breakpoint / anti-trace measure.
- **Live execution trace.** Intercepted `webmssdk.js` over the network and patched `N(n,t,r)` (register write), `m(n,t)` (XOR string decoder), and the dispatch loop `var f=O[u.u++]<<8|O[u.u++]; C[f](u)` to log — **side-effect-free logging only, no behavior changed.** Captured 20,000+ dispatches (capped), reached bytecode offsets 0..98,941 (essentially the entire program executes), observed 239 distinct opcodes live.
- **Nonce generator recovered and verified.** A dominant register-write loop builds 10-character blocks over `a-zA-Z0-9` as `floor(Number(String(Date.now())+"."+String(Math.random())) * 62) % 62`. Verified: `floor(1793019425111.1968 * 62) % 62 = 12 → 'm'`, matching the observed dispatch `UgTmp… → UgTmpm…`; sample blocks include `H0rLmdZqCL`, `mJjrXkMBoD`, `OmuzqfXc5L`. None of these blocks appear raw in the captured wire tokens.
- **Engine fingerprint observed.** The trace shows the VM executing `(-1).toFixed(80)` (→ error text `"toFixed() digits argument must be between 0 and 100"`, `length === 51` expected) and `Array.toString()` (→ `"function Array() { [native code] }"`, `.name === "Array"`) — a native-function/runtime-integrity probe layered on top of the collector fingerprint.
- **Native-code spoof detector.** Distinct from the `Array.toString()` check: `webmssdk.js` captures `t.A[938].v=Function.prototype.toString` and matches against `t.A[939].v=/\s*\(\)\s*{\s*\[\s*native\s+code\s*]\s*}\s*$/` — a **regex-based detector for patched `toString`**. Any instrumentation that rewrites `toString` is flagged; this is the actual anti-hook primitive.
- **Faithful executor.** Loading the shipped `webmssdk.js` (+ `_ex.js`) into an isolated page exposes `byted_acrawler` — `frontierSign`, `getReferer`, `init`, `registerWsSigner`, `report`, `setTTWebid(+V2)`, `setTTWid`, `setUserMode`. `frontierSign` is a bytecode entry `function X(n){ return Y(72103, t, this, arguments, 0, 25) }` — start the VM at offset 72103 with 25 registers. In-sandbox it returns genuine `X-Bogus` values per input (fresh VM execution each call).
- **X-Gnarly minted locally.** The runner (`tt-gnarly-runner3/4.mjs`) DNS-overrides Chromium, route-intercepts the CDN URLs for `webmssdk.js`, `_ex.js`, and PNS `loader`/`core.js` (serving local copies, CSP-compliant since URLs stay on `tiktokcdn-us.com`), loads the real `www.tiktok.com` shell, fulfills every `/api/*`, PNS config, and webcast call locally, hooks `fetch`, and drives one `/api/recommend/item_list/` call. **Result: 8 minted `X-Gnarly` values, 332 chars → 249 bytes each, version byte `0x31`/`0x32`, distinct per request, `X-Bogus` staying at its `1` stub — byte-for-byte the same family as live captures.** Paths signed include `/api/recommend/item_list/`, `/api/preload/item_list/`, `/api/ba/business/suite/permission/list/`, webcast wallet. The full chain (`webapp fetch → webmssdk VM mints X-Gnarly via the &-append opcode ~bytecode 122434 → Slardar → PNS fetch wrapper appends → network`) runs locally. The PNS bypass list (`127.0.0.1`, `localhost`, `is_test_only=1`, `slardar_heatmap`) is why local fulfillment runs clean.

**What stayed opaque:** the bytecode-derived secret that validates the `ttwid` 64-hex keyed-hash tail, and the fully decoded 248-byte `X-Gnarly` body (RC4/XOR output, not plaintext JSON). Both require single-stepping the VM to completion — feasible with the harness, multi-day.

## Signals, Tells & Live Behavior

We injected property traps **before** the SDK loaded and captured **726 navigator/WebGL/cookie reads** on the real page (`artifacts/instr-reads.json`):

| Signal | Value captured this run |
| --- | --- |
| `navigator.userAgent` | `Mozilla/5.0 … HeadlessChrome/14…` (256 reads) |
| `hardwareConcurrency` / `deviceMemory` | 12 (35 reads) / 32 (6) |
| `maxTouchPoints` / `platform` | 0 (9) / `Linux x86_64` (25) |
| `language` / `languages` | `en-US` (19 / 17) |
| `vendor` / `product` / `productSub` | `Google Inc.` / `Gecko` / `20030107` |
| `webdriver` / `onLine` / `cookieEnabled` | `true` / `true` / `true` |
| `screen.width×height` | 1280×720 (19 each) |
| `screen.colorDepth` / `pixelDepth` | 24 (2 each) |
| WebGL `getParameter` | **22 distinct params** incl. `VERSION`, `SHADING_LANGUAGE_VERSION`, all `MAX_*`, bit-depths, `UNMASKED_VENDOR_WEBGL` (`Google Inc. (Google)`), `UNMASKED_RENDERER_WEBGL` (`ANGLE (Google, Vulkan … SwiftShader)`) |
| `getExtension` | `WEBGL_debug_renderer_info`, `EXT_texture_filter_anisotropic` |
| `navigator.permissions` / `connection` | 63 reads / 49 reads |
| Cookies read | `ttwid`, `msToken`, `tt_csrf_token`, `tt_chain_token`, `gd_random` |

The deobfuscated collector also exposes a fixed **WebGL field list** — `supportedExtensions, antialias, blueBits, depthBits, greenBits, maxAnisotropy, maxCombinedTextureImageUnits, maxCubeMapTextureSize, maxFragmentUniformVectors, maxRenderbufferSize, maxTextureImageUnits, maxTextureSize, maxVaryingVectors, maxVertexAttribs, maxVertexTextureImageUnits, maxVertexUniformVectors, shadingLanguageVersion, stencilBits, version, vendor, renderer, gpu` — plus a transform that maps raw WebGL values to an encoded form. A parallel **WebGPU adapter-limits probe** enumerates `GPUAdapter.limits` (`maxBindGroups`, `maxBindingsPerBindGroup`, `maxDynamicUniformBuffersPerPipelineLayout`, `maxDynamicStorageBuffersPerPipelineLayout`, `maxSampledTexturesPerShaderStage`, `maxSamplersPerShaderStage`, `maxStorageBuffersInFragmentShaderStage`, …) — a second hardware fingerprint channel. Plugins (`loadPlugins`, `PLUGINS_LOAD_PREFIX`), storage (`device_id`, `USER_ID_COOKIE_NAME`, `DEVICE_ID_COOKIE_NAME`, `localStorage`/`sessionStorage`, `glueCodeForStorageSecurity`), and a regex that strips URL secrets `(cookie|auth|jwt|token|key|ticket|secret|credential|session|password)` are also present in the `k` table. The probe surface is broader still — `instr-probe.mjs` instruments `navigator.bluetooth`, `mediaDevices`, `credentials`, and `storage` (some return zero reads, but they're wired).

**Behavioral capture is event-typed and `isTrusted`-tagged.** `webmssdk.js` binds `keydown/keypress/click/dblclick/touchstart/touchmove/mousemove`; `webmssdk_ex.js` freezes numeric class maps — mouse `{mousemove:1,click:2,dblclick:3,mouseup:4,mousedown:5}`, touch `{touchstart:1,touchend:2,touchmove:3}`, keyboard `{l:1,L:2,m:3,M:4,ArrowUp:5,ArrowDown:6,Tab:7,…}` — and records `isTrusted:1` per event class. That's a **synthetic-event detector** and an input-biometrics vector, separate from the 10-char nonce blocks. The `k` table also carries Slardar-style error-sampling config (`getSubject`, `error_count`, `cab95892`, `cb44393b`, `conditional_sample_rules`, `captureOn…`) — the SDK ships error-report sampling rules, not just signing.

**Live same-bot matrix (tamper differential):**

| Experiment | Result |
| --- | --- |
| Different contexts, tampered nav/UA | `msToken` + `ttwid` differ |
| **Same context**, reload with tamper | `msToken` rotates |
| **Same context**, reload **no tamper (control)** | `msToken` **also** rotates |
| Two **byte-identical** contexts (fixed UA + identical injected signals) | `ttwid` device-id **differs**, `msToken` **differs** |

The token is *not* a pure deterministic hash of settable signals — there's a **nonce/session component** (the traced 10-char blocks) plus an **input-biometrics vector** (mouse/touch/keyboard class codes + `isTrusted` flags), so spoofing a handful of navigator/screen props cannot force a target token.

## Quirks & Novelties

- **Deepest obfuscation in the batch.** String table + substitution cipher + RC4 + numeric bytecode VM + self-hosting interpreter — materially more layered than the device-intel SDKs.
- **Self-hosting interpreter.** Base64 fragments of its own source `eval`'d at runtime defeat naive static breakpoints on the interpreter body.
- **Runtime state machine.** A numeric register table holding `msToken`/`ttwid`/`exBundleProof`/`bogusIndex` rather than a single compute function — the signing state is genuinely live.
- **Per-request nonce proven from trace.** `Date.now()` + `Math.random()` packed into 10-char blocks; explains the byte-identical-context divergence.
- **WebRTC STUN IP harvest.** `RTCPeerConnection` → `stun:stun.l.google.com:19302`, `createDataChannel("")`, `createOffer()`, ICE-candidate regex scrape — a local/reflexive IP leak gated only by a `vivobrowser` UA check. Active network probing, not passive collection.
- **Unload-time exfil path.** `sendBeacon` + `visibilitychange`/`pagehide`/`pageshow` flush — telemetry that survives page teardown, distinct from the in-page fetch.
- **Native-code spoof detector.** `Function.prototype.toString` captured and matched against `/\s*\(\)\s*{\s*\[\s*native\s+code\s*]\s*}\s*$/` — actively flags patched `toString`, separate from the `Array.toString()` runtime-integrity probe.
- **`isTrusted`-tagged input biometrics.** Frozen mouse/touch/keyboard class maps + per-event trust flags — a synthetic-event detector layered on the nonce generator.
- **WebGPU adapter-limits fingerprint.** `GPUAdapter.limits` enumeration alongside the WebGL field list — a second hardware channel.
- **PNS bypass list.** `127.0.0.1`, `localhost`, `is_test_only=1`, `slardar_heatmap` are explicitly skipped — the documented local-fulfillment evasion surface.
- **Faithful runner as proof-of-reproducibility.** Minting current `X-Gnarly` from saved bundles with zero TikTok interaction is a strong demonstration that signing is fully client-computed.
- **The `&`-append opcode.** `X-Gnarly` is stitched onto the request at ~bytecode 122434, then handed to the PNS fetch wrapper — the token never exists as a literal string in the bundle.

## Strengths, Weaknesses & Builder Takeaway

**Copy (defensive posture):**
- **Per-request nonce + fresh signature** bound to the request — defeats replay of a captured token and makes a single static signature useless.
- **Enforce the decision server-side.** The client is the data source; the server is the boundary. Bad signatures rejected server-side is exactly the right split.
- **Bind to runtime engine artifacts** (`toString` shape, error-message text) as an *additional* signal to catch engine-swap / stealth plugins.
- **Sign the exact request body/URL** (as the runner shows) so a signature cannot be moved between endpoints.

**Avoid:**
- **Treating obfuscation as a boundary.** String tables, VMs, and self-`eval`ing interpreters cost days, then fall to tracing. Do not put security weight on "the attacker can't read our bytecode."
- **Shipping the authority to the client.** Any single-page app can run the shipped code to mint tokens; obfuscation doesn't change that the signing pipeline is *in the bundle*.
- **Wiring real secret material into the client bytecode** (the `ttwid` keyed-hash tail is derived server-side/embedded but reachable by fully stepping the VM — a footgun, not a defense).

**Honest boundary:** ~65–70 on "resistance to determined RE" — breaks cheap mass-bypass, but not a trust boundary. The "encryption" is in-band-key transforms (XOR with keys embedded in bytecode/table, RC4 with an in-VM key) — cost, not secrecy. The version tag is one byte (`0x30..0x33`) and the opaque tail is high-entropy RC4/XOR output; no structural complexity in the wire form itself. Self-hosting `eval` is detectable by a determined attacker watching the interpreter reconstruct itself. The WebRTC/beacon layer adds real network-side signal, but it too is client-side and observable — the STUN probe leaks the client's own IP to the client's own candidate handler, and the beacon path is a transport, not a secret.

## Demo, Artifacts & Files

**Watch the capture** (terminal capture of `scripts/demo-tiktok.py` showing the complete minted X-Gnarly values — 332-char signatures per request, minted in-sandbox by the faithful runner, no truncation):

<img src="assets/videos/full-payload-demo.gif" width="720" alt="TikTok minted signatures demo" />

<video controls preload="metadata" width="720"><source src="assets/videos/full-payload-demo.mp4" type="video/mp4"></video>

Reproduce it yourself:

```bash
python3 scripts/demo-tiktok.py artifacts/gnarly-minted.json
```

The full minted values are also at [gnarly-minted.json](artifacts/gnarly-minted.json).
[Download the mp4](https://raw.githubusercontent.com/JWally/dfp-redteam-tiktok-web/main/assets/videos/full-payload-demo.mp4)

**Probe the live page** (loads the real TikTok web app via Chromium `--host-resolver-rules` DNS override, captures every outbound request + signature params, saves bundles; fulfills all API calls locally):

```bash
npm install
node scripts/tt-probe.mjs     # → probe-log.json + artifacts/ (local only)
```

**Artifacts & writeups in this repo:**
- `TIKTOK_WEB_VM_WRITEUP_2026_10_26.md` — full writeup (deployment, identity/signature state, the k-table + O-dispatch VM architecture, attack approach, honest boundaries, interview line)
- `TIKTOK_BOUNDARY_PUSH_2026_10_26.md` — honest-boundary push: string-table decoder, deobfuscated collector, extracted + inflated VM bytecode, live instrumentation
- `TIKTOK_VM_TRACE_2026_10_26.md` — live execution trace (nonce generator, engine fingerprint, opcode coverage)
- `TIKTOK_FAITHFUL_EXECUTOR_2026_10_26.md` — faithful executor exposing `byted_acrawler` / `frontierSign`
- `TIKTOK_GNARLY_RUNNER_2026_10_26.md` — the runner that mints `X-Gnarly` locally
- `CROSS_VENDOR_CRACK_TABLE_2026_10_26.md` — consolidated honest scores across the batch
- `scripts/
The WebRTC/beacon layer adds real network-side signal, but it too is client-side and observable — the STUN probe leaks the client's own IP to the client's own candidate handler, and the beacon path is a transport, not a secret.

## Demo, Artifacts & Files

**Watch the capture** (terminal capture of `scripts/demo-tiktok.py` showing the complete minted X-Gnarly values — 332-char signatures per request, minted in-sandbox by the faithful runner, no truncation):

<img src="assets/videos/full-payload-demo.gif" width="720" alt="TikTok minted signatures demo" />

<video controls preload="metadata" width="720"><source src="assets/videos/full-payload-demo.mp4" type="video/mp4"></video>

Reproduce it yourself:

```bash
python3 scripts/demo-tiktok.py artifacts/gnarly-minted.json
```

The full minted values are also at [gnarly-minted.json](artifacts/gnarly-minted.json).
[Download the mp4](https://raw.githubusercontent.com/JWally/dfp-redteam-tiktok-web/main/assets/videos/full-payload-demo.mp4)

**Probe the live page** (loads the real TikTok web app via Chromium `--host-resolver-rules` DNS override, captures every outbound request + signature params, saves bundles; fulfills all API calls locally):

```bash
npm install
node scripts/tt-probe.mjs     # → probe-log.json + artifacts/ (local only)
```

**Artifacts & writeups in this repo:**
- `TIKTOK_WEB_VM_WRITEUP_2026_10_26.md` — full writeup (deployment, identity/signature state, the k-table + O-dispatch VM architecture, attack approach, honest boundaries, interview line)
- `TIKTOK_BOUNDARY_PUSH_2026_10_26.md` — honest-boundary push: string-table decoder, deobfuscated collector, extracted + inflated VM bytecode, live instrumentation
- `TIKTOK_VM_TRACE_2026_10_26.md` — live execution trace (nonce generator, engine fingerprint, opcode coverage)
- `TIKTOK_FAITHFUL_EXECUTOR_2026_10_26.md` — faithful executor exposing `byted_acrawler` / `frontierSign`
- `TIKTOK_GNARLY_RUNNER_2026_10_26.md` — the runner that mints `X-Gnarly` locally
- `CROSS_VENDOR_CRACK_TABLE_2026_10_26.md` — consolidated honest scores across the batch
- `scripts/tt-probe.mjs` — DNS-override probe, captures requests + signature params, saves bundles, fulfills all API calls locally
- `scripts/demo-tiktok.py` — terminal demo of the full minted signatures
- `artifacts/` — signature samples (`X-Gnarly`/`msToken`/`X-Bogus`), request log, outbound hosts, bundle manifest, `gnarly-minted.json`, `instr-reads.json`, `deob/k-table.txt`, `deob/webmssdk_ex.deob.js`, `deob/vm-bytecode.bin`

**Scope & caveats:** all `/api/*` and PNS calls fulfilled to a local receiver; nothing forwarded. No user/auth data touched; no probing beyond the page's own calls. No full `X-Gnarly`/`msToken` algorithm reversal (multi-day; `X-Bogus` is publicly documented). Minting ≠ access — no merchant/access verdict was observed.
