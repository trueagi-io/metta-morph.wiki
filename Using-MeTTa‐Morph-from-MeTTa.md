Please see https://github.com/trueagi-io/metta-morph/tree/main/extend

Easiest use:
```
!(import! &self mettamorph)
!(compile! compileme.metta)
```
whereby compileme.metta contains your metta code that should be compiled to run in an optimized way.
The functions in compileme.metta can be called as if that file was simply imported to &self.