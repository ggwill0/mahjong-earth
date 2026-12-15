# Mahjong Earth website — Sunlit Table, 50 languages (built 2026-12-14, not posted)

Site to upload: site/ (its contents go into the mahjong-earth GitHub Pages repo, so the URLs stay
https://ggwill0.github.io/mahjong-earth/ , /support.html , /privacy.html , /terms.html).

- English at the root: index.html, support.html, privacy.html, terms.html.
- 49 other languages in folders: ar bn ca cs da de el en-au en-ca en-gb es es-419 fi fr fr-ca gu he hi hr hu id it ja kn ko ml mr ms nb nl or pa pl pt-br pt-pt ro ru sk sl sv ta te th tr uk ur vi zh-hans zh-hant.
- assets/: style.css, bundled fonts (Fraunces + Nunito Sans, SIL OFL, license files alongside), images, tiles, Apple's official localized "Download on the App Store" badges (unmodified).
- sitemap.xml, .nojekyll.
- Support, Privacy and Terms keep the existing English text (verified against the 1.2 source); other languages show the same header/footer/picker in their language plus a note that the English text is official.
- Rebuild: python3 tools/make_site.py (strings in tools/lang/<code>.json; app names in tools/app_strings.json; badges via tools/fetch_badges.py).
