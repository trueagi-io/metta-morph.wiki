At the end of mettamorph.scm in the SCHEME FUNCTIONS DIRECT USAGE section, one can not only make MeTTa aware of Scheme functions but also freely write own Scheme or C functions:

```
;custom Scheme function:
(define (callScheme num)
        42)

;custom C function:
#>
int callC(int test)
{
    return 42;
}
<#
(define callC (foreign-safe-lambda int "callC" int))
```
In MeTTa:

```
!(callC 1)
!(callScehem 1)
```