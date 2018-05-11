### Terminology options for grounding IDs in the NCBI disease dataset
- For annotating the corpus, the MEDIC vocabulary was used, which combines MeSH and OMIM and is [maintained by CTD](http://ctd.mdibl.org/downloads/#alldiseases). It is being updated monthly.
- D'Souza et al. include a [terminology file](https://github.com/jennydsuza9/disorder-normalizer/blob/master/ncbi-data/TERMINOLOGY.txt) in their released code, which seems to be derived from some version of MEDIC
- The [DNorm code](https://www.ncbi.nlm.nih.gov/research/bionlp/Tools/dnorm/) includes two versions of MEDIC, one from 2012 (when NCBI Disease was released) and another one from 2015.

### Notes
- The DNorm terminologies (which are in the original TSV format provided by CTD) offer an "alternative IDs" field (which has OMIM IDs, as MeSH seems to be preferred).
- In the 2012 version, there is a comment line on line 9681 (ie. not only in the header).

### Overlap test
- Comparison between the D'Souza terminology and the ones from DNorm: the D'Souza terminology is neither subset nor superset of any of the DNorm terminologies.
- Comparison between IDs found in the data (train+dev+test, type counts): DNorm 2012 has complete coverage if alternative IDs are considered (thus: the D'Souza terminology doesn't cover all concepts if IDs are taken literally, but maybe their evaluation script used some equivalence table)

The overlap test data can be found [here](attachments/terminology_choice.zip).

### Notes on ID notation
- DNorm always uses "MESH:" and "OMIM:" prefixes
- D'Souza always omits the prefix
- Corpus:
  - no "MESH:" prefix (with one exception), but always "OMIM:" prefix
  - alternative (?) IDs separated by pipes
  - compound (?) concepts have two IDs combined with plus signs
