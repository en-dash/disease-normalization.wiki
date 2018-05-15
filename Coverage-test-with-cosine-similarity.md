### Setup
* Terminology: 2012 snapshot of MEDICS (taken from DNorm), convert all names and synonyms to lower-case and map them to all IDs (preferred + alternative)
* Corpus: NCBI-disease training set
* index the terminology names with [simstring](http://www.chokkan.org/software/simstring/)
* use cosine similarity with varying thresholds to retrieve similarly looking terminology entries for each mention in the corpus (the candidate set fed into the CNN)
* if at least one of the candidates links to an ID found in the reference (compound concepts: a link for each component), count this as a match
* compute the proportion of matches (coverage) and the mean size (and std.dev.) of the candidate sets for every threshold value
* compute separate scores with duplicates removed (distinct mentions)

### Results

| Threshold | Coverage | Candidates     | Coverage (distinct) | Candidates (distinct) |
| :-------: | -------: | -------------: | ------------------: | --------------------: |
|    .7     |   0.739  |    9.8  (26.8) |         0.546       |    7.25 (19.9) |
|    .6     |   0.782  |   27.0  (63.8) |         0.643       |   23.1  (54.1) |
|    .5     |   0.834  |   86.1 (194)   |         0.733       |   79.5 (169)   |
|    .4     |   0.859  |  270   (554)   |         0.796       |  253   (480)   |
|    .3     |   0.885  |  696  (1230)   |         0.853       |  705  (1080)   |
|    .2     |   0.904  | 1290  (1800)   |         0.887       | 1510  (1670)   |
|    .1     |   0.922  | 2940  (2740)   |         0.921       | 3970  (2570)   |

Number of mentions: 5145  
Number of distinct mentions: 1596

[Raw data and script](attachments/coverage-search.zip)
