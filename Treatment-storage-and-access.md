
| Input | Storage | `has_binary_treatment()` | Throws `warning()` on Design creation |
|-|-|-|-|
| `numeric` 0/1 only | `numeric` | `TRUE` | No |
| `numeric` (anything besides 0/1)  | `numeric` | `FALSE`  | No |
| `factor` or `ordinal` with only 0/1 levels | `numeric` | `TRUE`  | Yes |
| `factor` or `ordinal` with numeric<sup>*</sup> levels besides just 0/1 | `numeric`  | `FALSE` | Yes |
| `factor` or `ordinal` with string levels | `character` | `FALSE`  | Yes |
| `character` | `character` | `FALSE`  | Yes |
| `logical` | `logical` | `TRUE` |  No |
| Conditional (e.g. `dose > 50`) | `logical` | `TRUE` | Yes<sup>**</sup> |
| Anything else | `numeric`<sup>***</sup> | <sup>***</sup> | Yes |

## Notes

All input types can optionally include `NA`, either in the direct treatment
variable, or as the result of the dichotomization.

If `has_binary_treatment()` column is `FALSE`, Design will require a
`dichotomization` before weights can be created. Note that in general
`has_binary_treatment()` will return `TRUE` in the cases above, or in any case
when there exists a dichotomization.

- *: Factor levels are always `character`; we convert them to `numeric` if
  possible otherwise leave as `character`.
- **: Warning on conditionals can be disabled with
  `options(flexida_warn_on_conditional_treatment = FALSE)`.
- ***: Attempts to converts to `numeric`; if successful follows rules as general
  `numeric`.
