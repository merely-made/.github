# merely

**Software that does what it says. Merely made!**

Merely builds tools for people who are their own infrastructure.
This company emerged from my decade-long obsession with creating a
different sort of browser.

Different how? Well fellas, I'm gonna step out of professionalism to be
honest and say I'm pissed. I, like the rest of us born in the 90s,
was promised Star Trek CGI and got Google Chrome. No offense,
as that's a tremendous product, but then we got every other browser,
and they were also Google Chrome, if not in engine then in spirit.

<p align="center">
  <a href="https://github.com/merely-made/turnstone"><img src="https://github.com/merely-made/turnstone/raw/main/assets/screenshots/tour.gif" alt="A captioned tour of Turnstone: browsing as a graph of pages, with a web page, a Gemini capsule and a Gopher menu open side by side" width="820"></a><br>
  <sub>Turnstone, the graph browser, recorded from its own test scenario.</sub>
</p>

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

## What I'm building

**[Turnstone](https://github.com/merely-made/turnstone)** is a browser
where pages, media and notes are nodes in a graph you can relate,
arrange and open together. It reads the web, Gemini and Gopher.

**[Woodshed](https://github.com/merely-made/woodshed)** is a practice
toolkit for musicians. Pick a chord and it shows you the fretboard,
plays it, and suggests what to practice next.

**[Knot Editor](https://github.com/merely-made/knot-editor)** edits Djot,
Gemtext and Scrolltext files where they already live, with a live preview,
and builds Gemini, Spartan and Scroll sites from them.

**[Cleromancy](https://github.com/merely-made/cleromancy)** is a tarot,
dice and astrology journal. Every reading keeps a record you can replay.

**[Isocosm](https://github.com/merely-made/isocosm)** is one simulated
world played three ways: a pixel-art virtual tabletop with peer-to-peer
play (Isocosm: VTT), an ecological roguelike of lineages (Isocosm:
Mesocosm), and a second-person action RPG (Isocosm: Eponym).

<table>
  <tr>
    <td width="50%"><a href="https://github.com/merely-made/woodshed"><img src="https://github.com/merely-made/woodshed/raw/main/assets/screenshots/stage-related-chord.png" alt="Woodshed showing an A7#5 chord across the fretboard with related chords and arpeggios below"></a><br><sub>Woodshed staging a chord and what relates to it.</sub></td>
    <td width="50%"><a href="https://github.com/merely-made/knot-editor"><img src="https://github.com/merely-made/knot-editor/raw/main/assets/screenshots/source-beside-preview.png" alt="Knot Editor with a Djot document on the left and its live preview on the right"></a><br><sub>Knot Editor: Djot source beside its preview.</sub></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://github.com/merely-made/isocosm"><img src="https://github.com/merely-made/isocosm/raw/main/assets/screenshots/battlemap-demo.png" alt="Isocosm's isometric battlemap with four tokens, terrain tools and turn order"></a><br><sub>Isocosm: VTT's battlemap.</sub></td>
    <td width="50%"><a href="https://github.com/merely-made/genet"><img src="https://github.com/merely-made/genet/raw/main/assets/screenshots/pelt-gemini.png" alt="A Gemini capsule rendered as a serif document by Genet"></a><br><sub>Genet rendering a Gemini capsule.</sub></td>
  </tr>
</table>

## What they're built on

**[Mere](https://github.com/merely-made/mere)** is the graph library
under all of it: addressable content, spatial layouts, local memory,
and trusted exchange between people.

**[Genet](https://github.com/merely-made/genet)** is a pure-Rust web
engine, forked from Servo, that apps embed for their own interfaces as
well as for web pages.

**[Murm](https://github.com/merely-made/murm)** moves data between
devices: peer connections, sync, and radio protocols.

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

## Foundations

[Netrender](https://github.com/merely-made/netrender),
[Vano](https://github.com/merely-made/vano),
[Errand](https://github.com/merely-made/errand), and the
[wgpu interop crates](https://merelyllc.com/repos/#repo-wgpu-graft) support the
platform and products above.

[merelyllc.com](https://merelyllc.com/) ·
[every repository and how they relate](https://merelyllc.com/repos/) ·
[community radio](https://merelyllc.com/radio.html) ·
[mark@merelyllc.com](mailto:mark@merelyllc.com)
