TOCS should be supplied to ATLAS in YAML or JSON format with the following structure:

```YAML
'@id': <string>
title: <string>
description: <string>, optional;
items:
- title: <string>
  uri: <string>
- title: <string>
  uri: <string>
```

The TOCWidget from `scaife-widgets` contains code to resolve uris that are CTS URNs to passages within the Scaife Viewer reader, and uris that are CITE URNs to other TOCs.

So for example, `urn:cite:scaife-viewer:toc.demo-root` has entries that resolve to `urn:cite:scaife-viewer:toc.crito-stephanus-jkt-1` and `urn:cite:scaife-viewer:toc.oaf-1`:

https://github.com/scaife-viewer/sv-mini-atlas/tree/develop/data/tocs

https://sv-mini.netlify.app/tocs
