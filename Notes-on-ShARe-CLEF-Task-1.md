# ShARe/CLEF Task 1

## Obtaining the datasets

Downloading the corpus and terminology isn't covered by the Makefile, because the process of acquiring them is too complex.

1. The corpus requires a license, which in turn requires passing an online course on bio ethics.
   The links are given [here][4].
2. The corpus provides a division into training and testing, but no development set.
   [This file](attachments/dev-set.fns) is a list of 50 file names taken from the training set (199 documents), which is used for validating the CNN.
   This dev set has a similar distribution as the whole training set wrt. to file size and document type (discharge summary, ECG report etc.).
3. The terminology used is SNOMED CT with UMLS identifiers (CUI).
   Get a UMLS license, download the 2012AB version, and use Metamorphosys to extract "Level 0 + SNOMED".
   Then run `python3 -m tzlink.datasets.share_clef /path/to/META /path/to/destination`, where "META" contains "MRCONSO.RRF" etc.
   The output is a TSV file, the location of which should be specified in the config (the default is `data/share-clef/SNOMED.tsv`).

## Test Set / SNOMED Version

There are two gold-standard versions of the test set, one using SNOMET 2012 (as used during annotations, contrary to the guidelines) and one based on SNOMED 2011.
In the latter one, a number of annotations got the ID removed (replaced with "CUI-less").
This is mentioned in the [forum accompanying the shared task][1].

The final results were calculated for both versions, and they were ["basically the same" according to Wendy Chapman][2] (cf. also the attached tables).
In the published overview paper, the SN2012 version was used.
As stated [here][3], this is the 2012AB UMLS version.

[1]: https://groups.google.com/forum/#!topic/share-clef-ehealth-2013---tasks-1-and-2/EQ15aRIatlg
[2]: https://groups.google.com/forum/#!topic/share-clef-ehealth-2013---tasks-1-and-2/Tdat2wfI6vw
[3]: https://groups.google.com/forum/#!topic/share-clef-ehealth-2013---tasks-1-and-2/TEeNVW7U4BY
[4]: https://sites.google.com/site/shareclefehealth/data