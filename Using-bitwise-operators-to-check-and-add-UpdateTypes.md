It is possible (and necessary) to have more than one `UpdateType` for a call to your script's Main method.  For instance, if you ave `UpdateType.Update1` set, then that means every server update will execute your script.  If there was no way to include other `UpdateTypes`, then you could never send any other updates to your script!

The reason why you can have more than one value for an `UpdateType` is because each value is equal to a bit.  No two values have the same bit, which means you can have any combination of UpdateType values mashed into one byte.
```
Example:
(not exact, need to check values)
  Trigger = 000001
  Update1 = 001000

  Trigger
+ Update1 = 001001
```

## Bitwise Operators

Bitwise operators are operators that are applied to 2 bits, or 2 series of bits (2 bytes for example).

### AND

If both bits are 1, the answer is one, otherwise 0.
```
Example:
    011010
AND 110110
  = 010010
```

### OR

If either bit is 1 (or both), the answer is one, otherwise 0.
```
Example:
    100110
 OR 010010
  = 110110
```

## Adding UpdateTypes with OR

What if you want to include `UpdateType.Update1`, but don't want to remove whatever `UpdteType` that triggered the script to begin with?  You can't do `updateType = UpdateType.Update1` since that would clear out the previous value of `updateType`.  Instead, use OR.
```
// Example:
updateType = updateType | UpdateType.Update1; // Assuming the UpdateType name used in Main is 'updateType'

// Or simplified to:
updateType |= UpdateType.Update1;
```
The above example is doing this:
```
   000001 (current value of updateType)
OR 001000 (value of UpdateType.Update1)
 = 001001 (previous value plus UpdateType.Update1)
```
Note that if the value of `UpdateType.Update1` was already in `updateType`, then nothing will change.

## Checking for UpdateTypes with AND

What if you want to check if a certain `UpdateType` is present in `updateType`?  You could do,
`if(updateType == UpdateType.Update1)`, but that will only work if there is only one UpdateType value in `updateType`.  Instead, use AND.
```
Example:
if ((updateType & UpdateType.Update1) == UpdateType.Update1)
{
    ...
}
```
The above example is doing this:
```
    001001 (current value of updateType)
AND 001000 (value of UpdateType.Update1)
  = 001000 (result to be compared with UpdateType.Update1, in this case True)
```
In other words, the only way that an AND operation with `UpdateType.Update1` can be equal to `UpdateType.Update1`, is if the the value of `UpdateType.Update1` is in `updateType`.  With this way of checking for `UpdateType` values, you can check if _any_ individual value is present in _any combination_ of values.