<p align="center">
  <img src="./profile-cover.svg" alt="cxi09l. Open source and Arabic tools." width="960">
</p>

I fix bugs in open source and build browser tools for Arabic captions and mixed-direction text. My starting point is usually the same: **make the failure easy to see and repeat.**

[Tool demos](#tool-demos) · [Merged contributions](#merged-contributions)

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

## Merged contributions

**WordPress Studio** · [Import URL rewriting ↗](https://github.com/Automattic/studio/pull/7057)  
Fixed database imports that rewrote `siteurl` but left `home` pointing to the original site when the two settings differed.

**Presettle** · [Accessible review tables ↗](https://github.com/fonaziero/presettle/pull/9)  
Added a name and explicit column headers for screen readers without changing the visible layout.

**slime-RPG** · [Filename translation failures ↗](https://github.com/BGLuis/slime-RPG/pull/133)  
Made the command report a provider failure instead of counting unchanged filenames as successful translations.

**obsidian-wiki** · [Viewer status with older indexes ↗](https://github.com/Ar9av/obsidian-wiki/pull/420)  
Kept the status check working for older index entries that recorded a count without storing file paths.

[Browse merged pull requests ↗](https://github.com/search?q=is%3Apr+author%3Acxi09l+is%3Amerged+-user%3Acxi09l&type=pullrequests)
