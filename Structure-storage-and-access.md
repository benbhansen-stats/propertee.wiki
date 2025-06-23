## Treatment

|input                                 |storage   |`has_binary_treatment` |
|:-------------------------------------|:---------|:----------|
|Numeric 0/1 only                      |integer   |TRUE       |
|Numeric NOT 0/1 only                  |integer   |FALSE      |
|factor with only 0/1 levels           |factor    |FALSE      |
|ordinal with only 0/1 levels          |ordered   |FALSE      |
|factor NOT 0/1 levels only            |factor    |FALSE      |
|ordinal NOT 0/1 levels only           |ordered   |FALSE      |
|factor with string levels (2 levels)  |factor    |FALSE      |
|ordinal with string levels (3 levels) |ordered   |FALSE      |
|character (2 levels)                  |character |FALSE      |
|character (more than 2 levels)        |character |FALSE      |
|logical                               |logical   |TRUE       |
|conditional (o > 2)                   |logical   |TRUE       |
|conditional (z == 1)                  |logical   |TRUE       |

### Notes

All input types can optionally include `NA`, either in the direct treatment
variable, or as the result of the dichotomization.

If `has_binary_treatment()` column is `FALSE`, Design will require a
`dichotomization` before weights can be created. Note that in general
`has_binary_treatment()` will return `TRUE` in the cases above, or in any case
when there exists a dichotomization.

## Units of Assignment

|inputs                |uoa1_storage |uoa2_storage |
|:---------------------|:------------|:------------|
|numeric + numeric     |integer      |integer      |
|numeric + factor      |integer      |integer      |
|factor + numeric      |integer      |integer      |
|factor + factor       |integer      |integer      |
|numeric + character   |character    |character    |
|character + numeric   |character    |character    |
|character + character |character    |character    |
|ordered + factor      |integer      |integer      |
|factor + ordered      |integer      |integer      |
|logical + numeric     |integer      |integer      |
|numeric + logical     |integer      |integer      |
|character + factor    |character    |character    |
