This page documents some workarounds regarding compatibility.
Some of these might become obsolete in future versions.

**Division**

Currently / uses Scheme division while MeTTa uses integer or float division dependent on the type.
For compatibility one can use the following function for integer division:

```
(= (IntegerDivide $a $b)
   (- (/ $a $b) (/ (% $a $b) $b)))
```

This function returns the same result in both MeTTa and MeTTa-Morph for both integers and floats with 0 after the comma.