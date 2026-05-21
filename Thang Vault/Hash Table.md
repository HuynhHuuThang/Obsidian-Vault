**Knowledge Include:**
- [[Symbol Table]]
- [[Hashing Technique]]

In programming if keys is small integer (0 < i < 10^6 ), a [[Symbol Table]] can be implemented by an array to store the responding values.
What happen if the keys is a very large integer ?
- the term 'if keys is small integer' is talking to the values itself not the number of the integer keys. For instance, array[100000000000000] is considered as a large array since it contain a large integer. 
- if the maximum key value is in the hundreds of thousands, an array is perfectly fine, if it is millions it mays still be fine if the memory is plentiful and the table is dense (most keys are used), if keys values is billions or larger the problem will come.
- an array of size 10^6 consume about 4 MB RAM storage 
- an array of size 10^9 consume about 4GB RAM storage for just the integer itself.

Why this happened ?
- Array is contiguous memory
- Accessing array[key] mean that the array must have allocated up to the largest index.
- each slot in array take 4 byte of memory. for example, {1,2,3,4,5} -> 5x4= 20 bytes of memory
- sparse large indices waste memory

In order to dealing with large integer hash table is created, by interpreting the key as an array index and 