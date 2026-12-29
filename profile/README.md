# merely

**Software that does what it says. Merely made!**

Merely builds local-first tools for people who are their own
infrastructure: a graph browser, the apps beside it, and the Rust stack
under them. The stack adapts existing projects where possible and writes
its own as a last resort. Where it has to build, it builds to the spec.
All of it is experimental, and all of it is open source.

<p align="center">
  <a href="https://github.com/merely-made/turnstone"><img src="https://github.com/merely-made/turnstone/raw/main/assets/screenshots/tour.gif" alt="A captioned tour of Turnstone: browsing as a graph of pages, with a web page, a Gemini capsule and a Gopher menu open side by side" width="820"></a><br>
  <sub>Turnstone, the graph browser, recorded from its own test scenario.</sub>
</p>

## Four architectural commitments

1. **Keep protocols and transports interchangeable.** A browser can learn a
   new protocol without changing how it organizes pages. A service can reach
   a peer over a different connection without changing what it offers.
2. **Build views from data.** A map, a list and a page can be projections
   of the same records. Each view can change without taking ownership of them.
3. **Share one wgpu device.** The web engine, the interface and the graph
   renderer should be able to use the same GPU resources to draw a frame.
4. **Compose software through WebAssembly, WIT and WASI.** WIT describes
   what a service needs and offers, whether it runs natively or as a
   WebAssembly component. The Component Model connects portable parts.
   WASI supplies standard interfaces to system services.

## Projects

**State, in one word:** *sketch* (design, little code) · *prototype* (runs, scope open) · *alpha* (try it from source) · *published* (versions on crates.io) · *fork* (maintained upstream fork).

### Apps

- **[Turnstone](https://github.com/merely-made/turnstone)** · prototype. A browser where pages, notes and media are nodes in a graph you relate and open together. Reads the web, Gemini and Gopher.
- **[Woodshed](https://github.com/merely-made/woodshed)** · alpha. Practice toolkit for fretted instruments: stage chords and scales, rehearse a set, loop it. Hosts the Hocket, Redshank and Ringdown ports.
- **[Knot Editor](https://github.com/merely-made/knot-editor)** · prototype. Edits Djot, Markdown, Gemtext and Scrolltext where the files live; builds Gemini, Spartan and Scroll sites.
- **[Cleromancy](https://github.com/merely-made/cleromancy)** · prototype. Tarot, dice and astrology journal. Every reading keeps a replayable record.
- **[Soothsayer](https://github.com/merely-made/soothsayer)** · prototype. A game about tailoring a fortune in verse and card trails to the person across the table.
- **[Isocosm](https://github.com/merely-made/isocosm)** · prototype. One simulated world played three ways: a peer-to-peer tabletop, an ecological roguelike (Mesocosm), and an action RPG (Eponym).

### Host and UI

- **[Graphshell](https://github.com/merely-made/graphshell)** · prototype. Hosts WebAssembly components and lets one app present and interact with another.
- **[Cambium](https://github.com/merely-made/cambium)** · prototype. Reactive Rust GUI toolkit for native and web applications over Genet.
- **[Scenograph](https://github.com/merely-made/scenograph)** · prototype. Scene layout, compilation and presentation engine alongside Genet.

### Engines

- **[Mere](https://github.com/merely-made/mere)** · prototype. Linked-data engine for a person's graph: who said what, where, and whether it was withdrawn.
- **[Genet](https://github.com/merely-made/genet)** · prototype. Web engine derived from Servo, rebuilt on its own style, layout and wgpu presentation.
- **[Vano](https://github.com/merely-made/vano)** · fork. Nova, the data-oriented JavaScript engine Genet runs natively.
- **[Bole](https://github.com/merely-made/bole)** · fork. Boa, the pure-Rust JavaScript engine for wasm and conformance checks.
- **[Didgeridoo](https://github.com/merely-made/didgeridoo)** · fork. piccolo, a sandboxed Lua VM.
- **[Inker](https://github.com/merely-made/inker)** · prototype. Turns an address into a document: picks the engine, runs the reader and smolweb lanes.
- **[Netrender](https://github.com/merely-made/netrender)** · prototype. Vello and wgpu renderer for display lists.
- **[Seiche](https://github.com/merely-made/seiche)** · prototype. Spatial runtime: bodies, voxels, fields, force layout.
- **[Errand](https://github.com/merely-made/errand)** · prototype. Small-web protocols: Gemini, Gopher, Spartan, Misfin, Nex and more.
- **[Emblem](https://github.com/merely-made/emblem)** · published. IconVG encoder and decoder, plus the Pictograph graph drawing helpers.

### Data, identity, compute

- **[Eidetic](https://github.com/merely-made/eidetic)** · prototype. Durable storage, graph history, replication and participant gates.
- **[Dramatis](https://github.com/merely-made/dramatis)** · prototype. Identity: keys, personas, contacts, secret custody.
- **[Gemot](https://github.com/merely-made/gemot)** · prototype. Community membership, governance, site generation and federation.
- **[Armillary](https://github.com/merely-made/armillary)** · prototype. Actors, execution and app residency.
- **[Distillery](https://github.com/merely-made/distillery)** · prototype. Model inference and compute jobs across your own devices.

### Network

- **[Murm](https://github.com/merely-made/murm)** · prototype. The peer layer: owns the iroh endpoint, with WebRTC, I2P and Reticulum carriers, sync sessions and conversations.
- **[p2mere](https://github.com/merely-made/p2mere)** · published. Fork of p2panda: signed logs, sync, group encryption.
- **[Retinue](https://github.com/merely-made/retinue)** · published. Reticulum and LXMF in Rust, radio interfaces, board firmware, Signalman.
- **[rtc](https://github.com/merely-made/rtc)** · fork. Sans-I/O WebRTC implementation maintained for Genet's WebRTC provider.

### Embedding in wgpu

- **[wgpu-graft](https://github.com/merely-made/wgpu-graft)** · published. Imports another GPU producer's frames, Servo's included, as wgpu textures.
- **[wgpu-scry](https://github.com/merely-made/wgpu-scry)** · published. System webviews (WebView2, WKWebView, WebKitGTK, WPE) as wgpu textures.
- **[wgpu-weld](https://github.com/merely-made/wgpu-weld)** · published. Chromium Embedded Framework as wgpu textures.
- **[wgpu-cue](https://github.com/merely-made/wgpu-cue)** · prototype. One set of browser controls over any of the engines above.

## Following along

This page changes when the map does. For where a repo stands, read the
Status section of its README. For how the repos depend on each other, see
[every repository and how they relate](https://merelyllc.com/repos/).
The apps run in the browser at [mer3ly.net](https://mer3ly.net/).

<details>
<summary>Why any of this</summary>

This company emerged from my decade-long obsession with creating a
different sort of browser.

Different how? Well fellas, I'm gonna step out of professionalism to be
honest and say I'm pissed. I, like the rest of us born in the 90s,
was promised Star Trek CGI and got Google Chrome. No offense,
as that's a tremendous product, but then we got every other browser,
and they were also Google Chrome, if not in engine then in spirit.

**Please, I beg, software that does not upsell**

It shouldn't cost you anything to make a note on your phone and open
it on your desktop. A business should not be built on an artificial cap
on networked storage when every device the product networks has
plenty of storage of its own! By and large we shit up the software to make
money, and I'm damn pissed.

So I'm making software to delicately extract the shittiest parts of my
digital experience and replace them with MPL-2.0 implementations. I am
making extremely biased choices about what I wanna make. I may charge a dollar
in app stores so I can live. But you can get the releases here for free anyway.

A few things I learned getting here:

- Tabs and pages are not sufficient GUI to represent browsing the web.
- A browser should help you understand, reach, and serve your own content.
- Communities should own and manage their data and computational resources.
- Coordination, curation, and learning line up with public, peer-governed
  inference. Those are also prime internet behaviors.
- The GUI that can do what tabs and pages can't is graphical data projection.
- Designing to a standard makes long-term solo development tractable.
  It's nice to have a guide. Thank you W3C!
- A web rendering engine is powerful and flexible enough to be its own GUI.
- One GPU device shared up and down the stack, an unhealthy attachment to
  wgpu, and cross-platform ambitions work well together.

</details>

[merelyllc.com](https://merelyllc.com/) ·
[community radio](https://merelyllc.com/radio.html) ·
[mark@merelyllc.com](mailto:mark@merelyllc.com)

---

*This readme is periodically refreshed with an automated workflow. I edit as needed but take it with a grain of salt!*
