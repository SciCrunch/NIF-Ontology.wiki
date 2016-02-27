## Protege
Following the transition to ttl for serializing nifstd you will need to use an ontology loader that can serialize ttl files deterministically. The excellent news is that [protege 5 beta 21+](https://github.com/protegeproject/protege/releases/tag/protege-parent-5.0.0-beta-21) now uses owlapi 4.1.3 which has deterministic turtle, so as long as you use beta 21 or a newer version of protege you should have no issues getting good diffs after serialization.

## Caution
Please note that at the moment ttl serialization used when gathering ontologies does not use the deterministic serialization scheme needed to produce good diffs for nifstd.


