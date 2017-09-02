## Protege
1. Download and install Protege 5 [here](http://protege.stanford.edu/products.php#desktop-protege)
2. Load and edit the ontology in Protege.
3. Run the reasoner (elk if the whole ontology or FACT++ if a smaller subset) to check for any issues.
4. Save your changes to turtle format (ttl).
5. Run [ttlfmt.py](https://github.com/tgbugs/pyontutils/blob/master/ttlfmt.py) on any of the files you have modified before committing changes so that the diffs will be minimal and the format will match the default in NIFSTD.

## How to load the development version of nif.ttl
1. clone this repository `git clone https://github.com/SciCrunch/NIF-Ontology.git` (or your fork)
2. navigate to `NIF-Ontology/ttl/` and run protege from that folder so that the `catalog-v001.xml` located there can point to the local versions of the ttl files.
3. From the protege interface load `NIF-Ontology/ttl/nif.ttl` and edit away!
4. Make sure to set `View -> Show all loaded ontologies` otherwise deprecated classes will be missing their annotations.

## Running the reasoner
In order to get ELK to work correctly with NIF there are currently some modifications that are necessary. Specifically all ontologies must be imported from their canonical URI. There is a patch file that simplifies this process: run `patch -p1 -i dev-reasoner.patch` from the base directory and the import chain will be updated accordingly. With this done follow steps 2 and 3 [above](https://github.com/SciCrunch/NIF-Ontology/wiki/Editing-nifstd#how-to-load-the-development-version-of-nifttl). The catalog.xml file is already configured to point the canonical URIs to the correct local versions. Eventually this will not be needed, but for the time being it is critical. 