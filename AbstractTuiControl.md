An abstract class for creating your custom controls.

Similar to [ControlValueAccessor](https://angular.io/api/forms/ControlValueAccessor) but with access to actual control instance and various quality of life functions.

Extends [[AbstractTuiInteractive]]

# Public API

## Inputs

* `readOnly`: boolean = false

* `pseudoValidation`: [[TuiValidation]] | null = null — forced validation status

## Public properties

* `get control()`: AbstractControl | null — control behind component

* `get validation()`: [[TuiValidation]] — actual validation

* `get computedValidation()`: [[TuiValidation]] — validation taking `pseudoValidation` into account

* `get value()`: T — typed control value