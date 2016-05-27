This page will propose standards for CMF 2.0

Current proposals:

1. Library file structure: use src/ and test/ directories (dtl)
3. Drop PHP 5.4 support (dtl)
  1. Use of separate libraries for heavy integrations
  2. Use of ::class
  3. New array syntax.
4. Removing the %parameters% from the DI XML files (dtl)
5. Minimum Symfony version: 2.8 (dtl)
6. Use PSR-4 (dtl)

## Notes

### 1. Library file structure

For example:

```
/
    src/
    tests/
        Unit/
        Functional/
```

Possible we could add an `app` or `example` directory for the test kernel or 
kernels:

```
/
    example/
        app/
            AppKernel.php
            console
        src/
            AcmeBundle/
    src/
    tests/
        Unit/
        Functional/
```
