## Protege
### Use Protege 5
1. Download and install protege here http://protege.stanford.edu/products.php#desktop-protege

~~Following the transition to ttl for serializing nifstd you will need to use an ontology loader that can serialize ttl files deterministically. The excellent news is that [protege 5](https://github.com/protegeproject/protege-distribution/releases/tag/protege-5.0.0) now uses owlapi 4.1.3+ which has deterministic turtle, so as long as you use protege 5 or later, you should have no issues getting good diffs after serialization.~~

~~NOPE! Turns out that [protege 5 beta 21](https://github.com/protegeproject/protege/releases/tag/protege-parent-5.0.0-beta-21) is the last known good version. The production release of protege 5 uses some other ttl serializer which produces absolute garbage and cannot be easily configured.~~

### Use [ttl-convert](https://github.com/tgbugs/ttl-convert)
In order to make diffs human readable please use [ttl-convert](https://github.com/tgbugs/ttl-convert) to transform the ttl the Protege outputs into the format that matches NIFSTD.


### How to load the development version of nif.ttl
1. clone this repository `git clone https://github.com/SciCrunch/NIF-Ontology.git` (or your fork)
2. navigate to `NIF-Ontology/ttl/` and run protege from that folder so that the `catalog-v001.xml` located there can point to the local versions of the ttl files.
3. From the protege interface load `NIF-Ontology/ttl/nif.ttl` and edit away!
4. Make sure to set `View -> Show all loaded ontologies` otherwise deprecated classes will be missing their annotations.


## Caution
Please note that at the moment ttl serialization for gathering ontologies does not use the deterministic serialization scheme needed to produce good diffs for nifstd.