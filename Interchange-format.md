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
         'id': 'D008661'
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