### Using MeTTa‐Morph from MeTTa

Please see https://github.com/trueagi-io/metta-morph/tree/main/extend

From file:
```
!(import! &self mettamorph)
!(compile! compileme.metta)
```
whereby compileme.metta contains your metta code that should be compiled to run in an optimized way.

Alternatively it can be done in a code string:

```
!(import! &self mettamorph)
!(compile! "
YOUR_METTA_CODE
")
```

Or from a Tuple:

```
!(import! &self mettamorph)
!(compile! (
YOUR_METTA_CODE
))
```