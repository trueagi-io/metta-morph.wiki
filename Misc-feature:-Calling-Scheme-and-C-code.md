At the end of mettamorph.scm in the SCHEME FUNCTIONS DIRECT USAGE section, one can not only make MeTTa aware of Scheme functions but also freely write own Scheme or C functions:

```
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
!(CFunc 1)
!(SchemeFunc 1)
```