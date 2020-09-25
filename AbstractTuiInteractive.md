An abstract class for creating interactive components

# Public API

## Inputs

* `focusable`: boolean = true — component is focusable with keyboard _(managed by implementation)_

* `nativeId`: string = '' — id for native attribute of main nested HTMLElement _(managed by implementation)_

* `pseudoFocused`: boolean | null = null — forced focused state

* `pseudoHovered`: boolean | null = null — forced hovered state

* `pseudoPressed`: boolean | null = null — forced pressed state

## Outputs

* `focusedChange`: boolean

* `pressedChange`: boolean

* `hoveredChange`: boolean

* `focusVisibleChange`: boolean

## Abstract properties

* `abstract disabled`: boolean — 

* `abstract focused`: boolean — typically a getter in implementation to check if component is focused

## Public properties

* `hovered` = false — hovered state _(managed by implementation)_

* `pressed` = false — pressed state _(managed by implementation)_

* `focusVisible` = false — keyboard focus state _(managed by implementation)_

* `get id()`: string — id falling back to auto-generated unique string if `nativeId` is not provided

Computed getters taking forced states and disabled state into account:

* `get computedHovered()`: boolean

* `get computedPressed()`: boolean

* `get computedFocusable()`: boolean

* `get computedFocused()`: boolean

* `get computedFocusVisible()`: boolean

    