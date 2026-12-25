<p align="center">
  <img src="./profile-cover.svg" alt="cxi09l. Open source and Arabic tools." width="960">
</p>

# Adnan Ibrahim · `cxi09l`

I fix open-source bugs and build browser tools for Arabic captions and mixed-direction text. I start by making the bug easy to reproduce.

**64 merged pull requests across 45 repositories outside my account** · [GitHub activity](https://github.com/search?q=is%3Apr+author%3Acxi09l+is%3Amerged+-user%3Acxi09l&type=pullrequests) · December 2026

[Selected contributions](#selected-contributions) · [Tool demos](#tool-demos)

## Selected contributions

- **ImageMagick** · [APNG frame timing](https://github.com/ImageMagick/ImageMagick/pull/9227). Preserved each frame's delay when exporting animations with variable timing.
- **WordPress Studio** · [Database import URLs](https://github.com/Automattic/studio/pull/7057). Fixed imports that left `home` pointing at the original site when it differed from `siteurl`.
- **Pygments** · [RTF syntax highlighting](https://github.com/pygments/pygments/pull/3663). Restored the default style fallback so unstyled LilyPond tokens no longer crashed the formatter.
- **Boost.Graph** · [Subgraph test cleanup](https://github.com/boostorg/graph/pull/712). Replaced edge-iteration macros with range-based loops without changing the test assertions.
- **Tabler** · [Empty states in scrolling tables](https://github.com/tabler/tabler/pull/4044). Documented how to keep the empty message visible as a wide table scrolls.

## Tool demos

<table width="100%">
  <tbody>
    <tr>
      <td>
        <h3>Arabic Subtitle Safe-Area Preview</h3>
        <a href="https://cxi09l.github.io/arabic-subtitle-safe-area/"><img src="./tool-caption-frame.svg" width="100%" alt="Live sample showing an Arabic caption crossing the bottom guide of a vertical video, with the flagged cues alongside it."></a>
        <p>Check where Arabic captions land in a vertical video and flag cues that cross your placement guides. The video and captions stay in your browser.</p>
        <p><a href="https://cxi09l.github.io/arabic-subtitle-safe-area/"><strong>Open the demo ↗</strong></a> · <a href="https://github.com/cxi09l/arabic-subtitle-safe-area">Source code</a></p>
      </td>
    </tr>
    <tr>
      <td>
        <h3>Bidi Repro Cards</h3>
        <a href="https://cxi09l.github.io/bidi-repro-cards/"><img src="./tool-bidi-frame.svg" width="100%" alt="Live workbench comparing a mixed Arabic and English line with its rendered browser reference and direction controls."></a>
        <p>Compare how a mixed-direction line renders, inspect its exact UTF-8 bytes, and export a fixture and Markdown for a bug report.</p>
        <p><a href="https://cxi09l.github.io/bidi-repro-cards/"><strong>Open the demo ↗</strong></a> · <a href="https://github.com/cxi09l/bidi-repro-cards">Source code</a></p>
      </td>
    </tr>
  </tbody>
</table>
