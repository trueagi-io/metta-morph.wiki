Here we see possibilities that are beyond the standard use of MeTTa-Morph.

### Calling Scheme and C code

At the end of mettamorph.scm in the SCHEME FUNCTIONS DIRECT USAGE section, one can not only make MeTTa aware of Scheme functions but also freely write own Scheme or C functions. This might come handy if you want to interop with existing Scheme functions or high-performance codes.

```
;MeTTa function simply using a Scheme library function:
(define index-atom list-ref)

;custom Scheme function:
(define (SchemeFunc num)
        42)

;custom C function:
#>
int CFunc(int test)
{
    return 42;
}
<#
(define CFunc (foreign-safe-lambda int "CFunc" int))
```
In MeTTa:

```
!(index-atom (1 2 3) 1)
!(CFunc 1)
!(SchemeFunc 1)
```

### Using MeTTa features in Scheme

Additionally since MeTTa is implemented with Macros, at the bottom of mettamorph.scm one has access to MeTTa features, whereby the MeTTa language constructs are upper-case to distinguish them from the Scheme counterparts, and MeTTa symbols have to start with ' to distinguish them from function calls:

```
(= (mytest $A)
   (Let $X 3
        (If (== $X 3)
            ('just 'a 'number $A) 'nope)))
```

These syntactic distinctions are of course not needed when Mettamorph is used in the standard way, as it then assumes MeTTa constructs by default and the autoquote.py post-processing step analyzes which are functions and which are symbols.