# Internal document representation

Used for inter-module communication.

## Spec
The best explanation is always by example:

```py
{
 'docid': '8808605',
 'sections': [
   {
     'text': 'Somatic-cell selection is a major determinant...',
     'offset': 0,
     'mentions': [
       {
         'start': 154,
         'end': 171,
         'text': 'enzyme deficiency',
         'type': 'DiseaseClass',
         'id': ({'D008661'},),
       }
     ]
   },
   {
     'text': 'X-chromosome inactivation in mammals is regarded...',
     'offset': 173,
     'mentions': [
       {
         'start': 203,
         'end': 254,
         ...
       },
       {
         'start': 399,
         ...
       }
     ]
   }
 ]
}
```

This is the beginning of the dev set of the NCBI disease corpus.

**Note:**
The ID is embedded in a nested structure, because it doesn't always have a single value.
In the NCBI disease corpus, there are compound concepts which have multiple IDs separated by "+".
Also, multpile alternative IDs are sometimes given (separated by "|").
Therefore, the ID field is represented as a tuple of component IDs (all of which are required for a correct prediction).
Each component is a set of alternatives (only one of which is required for a correct prediction).
Most of the time, this is a singleton ("1-tuple") containing a single-member set.