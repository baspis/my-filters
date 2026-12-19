# dns/filter.txt

Merged DNS blocklist (HaGeZi Multi PRO + 280blocker domain_ag), published on the single-commit `dist` branch to keep `main` history small.

Subscribe:

```text
https://raw.githubusercontent.com/baspis/my-filters/dist/dns/filter.txt
```

`@@` exception rules from upstream are **not** included. Non-DNS rules, `$badfilter` pairs, and redundant subdomains (after exclusions) are removed at build time. See the [root README](../README.md).

The parent rule `||rsc.cdn77.org^` is intentionally excluded from output before subdomain pruning, so more specific `*.rsc.cdn77.org` entries are kept.
