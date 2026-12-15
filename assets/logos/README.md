# Tool logos

These marks identify the third-party tools shown in the Quiet Engine overview.
They are bundled locally so `quiet-engine.html` renders offline and the README
image can be rebuilt without relying on third-party image servers.

The third-party logos are not covered by Quiet Engine's MIT license. Names and
logos remain the property of their respective owners; inclusion describes the
workflow and does not imply endorsement. See each owner's applicable brand terms.

## Sources

Retrieved 15 December 2026:

- [Claude — website icon](https://claude.com/icon.svg) · `claude.svg`
- [Obsidian — official gradient mark](https://obsidian.md/images/obsidian-logo-gradient.svg) · `obsidian.svg`
- [Google Drive — Google-hosted product icon](https://www.gstatic.com/images/branding/product/2x/drive_2020q4_48dp.png) · `google-drive.png`
- [Gmail — Google-hosted product icon](https://www.gstatic.com/images/branding/product/2x/gmail_2020q4_48dp.png) · `gmail.png`
- [HubSpot — integration mark hosted by Granola](https://www.granola.ai/meetingPlatformLogos/hubspot-icon.svg) · `hubspot.svg`
- [Apollo — website icon](https://www.apollo.io/icon.svg?icon.11df6mby0rn6l.svg) · `apollo.svg`
- [Granola — website icon](https://www.granola.ai/favicon/favicon.svg) · `granola.svg`
- [LinkedIn — Simple Icons 13.21.0 (CC0 icon collection; trademark rights remain with LinkedIn)](https://raw.githubusercontent.com/simple-icons/simple-icons/13.21.0/icons/linkedin.svg) · `linkedin.svg`

Obsidian's brand reference: https://obsidian.md/brand
LinkedIn's brand reference: https://brand.linkedin.com/downloads

## Rebuild the overview

Open `../quiet-engine.html` in a browser. The canonical desktop composition is
1280 CSS pixels wide; export a full-page screenshot at a device scale of 2 to
`../quiet-engine-overview-<hash>.png`, where `<hash>` is the first eight characters
of the PNG's SHA-256 hash. Update the image path in the repository README and
remove the previous PNG when the artwork changes. Each image version gets its
own URL so browsers and GitHub caches cannot reuse an older diagram.

The HTML also adapts to narrow screens. No network requests, external fonts, or
runtime libraries are needed.
