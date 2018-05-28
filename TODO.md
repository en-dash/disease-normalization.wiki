Status             | Who  | Task
:----------------: | ---- | ----
:white_check_mark: | Lenz | [specs for the document interchange format](Interchange-format)
:white_check_mark: | Li   | [preprocessing module for parsing the NCBI disease corpus](../blob/master/src/preprocessing/parse_NCBI_disease_corpus.py)
:white_check_mark: | Lenz | [provisional candidate generation with cosine similarity](Coverage-test-with-cosine-similarity)
|                  | ?    | extend candidate generation to include synonyms, eg. through embeddings of subword units
:white_check_mark: | Li   | get access to the ShARe/CLEF dataset
|                  | Li   | find out how to use the ShARE/CLEF dataset
|                  | Li   | find out more about using [BPE](https://en.wikipedia.org/wiki/Byte_pair_encoding) for [creating subword units](https://www.aclweb.org/anthology/P/P16/P16-1162.pdf)
:white_check_mark: | Lenz | get the CNN to trainable stage
:white_check_mark: | Lenz | write prediction logic (feed the CNN and make use of its scores)
:white_check_mark: | Lenz | write an evaluation script for NCBI-disease
:white_check_mark: | Lenz | [implement a Keras layer for the similarity matrix of document and dictionary vector](../blob/a82bcad56e9592b9f7966f24c6d6821c0105d0b4/src/rank/cnn.py#L113)
|                  | Kai  | find a way/data to pretrain the CNN
|                  | Kai  | use the context of mentions and dictionary entries (definitions?) to improve predictions (eg. addressing ambiuguity)
|                  | Lenz | find out why using `sample_weight` for duplicate removal dramatically increases training loss
|                  | Lenz | (probably connected to the above:) find out why the number of samples varies slightly from run to run
:white_check_mark: | Lenz | improve the evaluation script (canonical IDs, unreachable targets)
|                  | Lenz | write a validation callback for learning ranking accuracy (instead of sample-pair accuracy)
