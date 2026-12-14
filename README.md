# admiral-blocklist

A small, hand-maintained blocklist of the domains that serve Admiral's "You're missing out!" anti-adblock wall on news.com.au and other News Corp sites.

Admiral moves its modal to a new domain every few days, usually an aged two-word `.com` (for example `pingiris.com`, `spoonfulzine.com`). The larger Admiral lists tend to lag behind, so this list adds each new host as soon as it shows up.

## Use it

Raw list URL:

```
https://raw.githubusercontent.com/wander00-1/admiral-blocklist/main/admiral.txt
```

- **Pi-hole:** Lists (Adlists) > add the URL above, then update gravity.
- **AdGuard Home:** Filters > DNS blocklists > Add blocklist > Add a custom list.
- **uBlock Origin:** Filter lists > Import, paste the URL.

## Format

One domain per line, `#` for comments. The date comment above each group is when that host was first seen.

## How hosts are found

Load news.com.au in a browser without DNS blocking, list the page's network requests, and look for the unfamiliar host serving a script path ending in `ModalEngage` (sometimes %-encoded).

## Related lists

- [firebog Admiral.txt](https://v.firebog.net/hosts/Admiral.txt)
- [LanikSJ/ubo-filters getadmiral-domains](https://github.com/LanikSJ/ubo-filters)
- [jkrejcha/AdmiraList](https://github.com/jkrejcha/AdmiraList)
