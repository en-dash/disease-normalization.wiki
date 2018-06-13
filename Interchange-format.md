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
         'id': frozenset({'D008661'}),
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
The ID is embedded in a complex structure, because it doesn't always have a single value (eg. in the NCBI disease corpus, some IDs map to multiple preferred IDs in the MEDIC terminology).
The structure must be a hashable sequence, such as a `tuple` or `frozenset`, or any custom type that has a `__contains__` method.
In evaluation, the correctness of a predicted ID is determined through membership test, ie. `prediction_id in reference_id`.

In the NCBI disease corpus, there are composite and multi-concept mentions which have multiple IDs separated by "|" and "+", respectively.
These are parsed into a custom class that takes care of this.