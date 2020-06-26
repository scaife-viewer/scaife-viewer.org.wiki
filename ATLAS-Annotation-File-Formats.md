## Token Annotations

Path:

```
data/annotations/
  |- token-annotations
    |- <work-part-urn>.csv
```

Supported formats:
- CSV

Header:

Header row values should match the attributes on the `Token` model:

```
ve_ref,value,word_value,lemma,gloss,part_of_speech,tag,case,mood
```

Sample file:

Path:

`data/annotations/token-annotations/tlg0012.tlg001.perseus-grc2.csv`

```
1.1.t1,μῆνιν,μῆνιν,μῆνις,,noun,n-s---fa-,accusative,
1.1.t2,ἄειδε,ἄειδε,ἀείδω,,verb,v2spma---,,imperative
1.1.t3,θεὰ,θεὰ,θεά,,noun,n-s---fv-,vocative,
1.1.t4,Πηληϊάδεω,Πηληϊάδεω,Πηληιάδης,,noun,n-s---mg-,genitive,
1.1.t5,Ἀχιλῆος,Ἀχιλῆος,Ἀχιλλεύς,,noun,n-s---mg-,genitive,
```