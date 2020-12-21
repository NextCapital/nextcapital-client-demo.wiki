<!-- template - copy and paste
## `methodName(arg1Name: arg1Type, ...) : returnType`

(description goes here)

### Interface // optional if the method is simple. All sections optional.

#### Inputs

#### Return Value

#### Potential Errors

### Example

```javascript
```
-->

# ColorService

All NextCapital embedded UIs make use of [CSS variables](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) under-the-hood for colors. This allows to change colors dynamically at runtime.

For partners that allows plans to customize stuff like colors, the `ColorService` allows using those custom colors within the NextCapital experience as well. Once colors are updated via the service, all NextCapital embedded UIs will immediately update to use the new colors.

The CSS variables used will all have a `--vds-` prefix, and are defined on `:root`. Any overrides set by `ColorService` will live on `document.documentElement`. These variables initialize to values from the branding configuration.

## `CONFIG` and `COLORS` constants

The `ColorService.CONFIG` constant contains the full set of `root` and `derived` colors. All top-level keys on this object are the root colors, and any sub-keys are any colors that will be automatically derived from the root color. While root colors should be pretty stable, derived colors may change without notice.

So, it is best to use the `ColorService.COLORS` constant, which lists the name of all root colors.

## `getVariableName(name: string) : string`

Converts the camel case (eg: `colorName`) into its CSS variable name (eg: `--vds-color-name`).

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { ColorService } = getClient():

console.log(ColorService.getVariableName('colorName'));
```

## `getColor(name: string) : string`

Returns the current value for the given color.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { ColorService } = getClient():

console.log(ColorService.getColor('active'));
```

## `setColorVariable(name: string, color: string)`

Sets an individual color variable to the given value. Because this does not also set derived colors, usually you'll want to use `setColor` instead.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { ColorService } = getClient():

ColorService.setColorVariable('active', '#0CA479');
```

## `setColor(name: string, color: string, overrides: optional - object)`

Sets the given color variable, and also sets any derived colors automatically as well. Overrides to these derived colors can also be provided.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { ColorService } = getClient():

ColorService.setColor('active', '#0CA479', { activeDarken10: '#0BA064' });
```

## `setColors(mapping: object)`

Calls `setColor` for each root color on the mapping, treating any other keys on the mapping as overrides. This method can be used to set multiple colors at once.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { ColorService } = getClient():

ColorService.setColors({
  active: '#0CA479', 
  activeDarken10: '#0BA064',
  emphasis: '#1DC985'
});
```