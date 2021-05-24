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

# RIC

The Retirement Income Calculator (RIC) module provides a means for interacting with the RIC API.

🚨 This is not yet hooked up to the live RIC API. It currently returns stubbed example data. 🚨 

NOTE: This module is only exposed for certain solutions.

## `hasLoaded() : boolean`

Returns `true` if a call to `readLatest` has completed, and there is data loaded for `getLatest` to return.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { RIC } = getClient();

if (RIC.hasLoaded()) {
  console.log('data has loaded');
} else {
  console.log('data has NOT loaded');
}
```

## `getLatest() : object|null`

Returns the most recent API result, or `null` if there is none. Notably, this does NOT make an API request. Use `readLatest` to make the API request to get the data.

See the RIC API documentation for the output format schema.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { RIC } = getClient();

const data = RIC.getLatest();
console.log(`projected target income: ${data.projected_target_income}`);
```

## `readLatest({ reload = false : boolean }) : Promise<Object>`

Returns a promise that will resolve with the RIC API result. If the API has already been called, by default it will resolve with the last result immediately without making another API call. To force it to make another API request, call with `{ reload: true }`.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { RIC } = getClient();

async function example(reload = false) {
  const data = RIC.readLatest({ reload });
  console.log(`projected target income: ${data.projected_target_income}`);
}
```
