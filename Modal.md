# Modal

## Props

| Name | Type | Default | Desc. |
|-|-|-|-|
| `modalValue` | `boolean` | required | The current state of the modal. |
| `closable` | `boolean` | `true` | Determines if the modal will be closable. |

## Slots

| Name | Desc. |
|-|-|
| default | Modal content. Only used when one of `header`, `body`, or `footer` slots are not set. |
| `header` | Modal header content. |
| `body` | Modal body content. |
| `footer` | Modal footer content. |