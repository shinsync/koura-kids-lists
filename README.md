# Koura Kids: web lists

The lists the Koura Kids app (https://koura.page/kids/) uses to stop sites, published weekly. The app fetches them
from koura.page and takes them only if `manifest.sig` checks out with the key built into the app.

- `kids/manifest.json`: the version and each list's SHA-256, size and count; `kids/manifest.sig`: its ECDSA P-256 signature
- `kids/<sha256>.bin`: a list. "KKB1", the count (4 bytes, big-endian), then the first 6 bytes of SHA-256 of each
  domain (lower case), sorted

Sources: The Block List Project (MIT), UT1 Blacklists by Fabrice Prigent, Université Toulouse Capitole
(https://dsi.ut-capitole.fr/blacklists/, CC BY-SA 4.0), and lists made for Koura Kids. The lists made from UT1 are
offered under CC BY-SA 4.0. This repository keeps only the latest week.
