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

# CopyHelper

The `CopyHelper` provides a set of tools designed primarily to help configure copy. While this tool technically can be used to override the copy provided by NextCapital, we do *NOT* recommend doing this. Instead, use the tool to prototype copy changes, then deliver those proposed changes to NextCapital so that we can implement them. The reason for this is that copy keys and change without notice, so any copy your configure can also break without notice.

The overall process of using this tool goes something like:

1. Find the copy in an embedded UI that you want to configure
2. Enable the debug tool
3. Find the corresponding copy key (eg: `some.path.to.copy`)
4. Use the tool to find the configured copy for the key
5. Use the tool to override the copy at that key with the new copy
6. Disable the debug tool
7. Verify that the copy looks correct in the application
8. Write down the key and new copy, provide to NextCapital for implementation

## `isCopyDebugging() : boolean`

Returns `true` if the copy system is in debug mode.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

if (CopyHelper.isCopyDebugging()) {
  console.log('copy is in debug mode');
} else {
  console.log('copy is NOT in debug mode');
}
```

## `disableCopyDebugMode() : void`

Disables the debug mode for the copy system. Copy will be evaluated to plain english as normal in embedded UIs.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

CopyHelper.disableCopyDebugMode();
```

## `enableCopyDebugMode() : void`

Enables the debug mode for the copy system. The copy keys will display in place of the actual copy in the embedded UIs.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

CopyHelper.enableCopyDebugMode();
```

## `getRegisteredCopy() : object`

Returns all currently registered copy from the copy system. The return object from this method will be quite large, and will be structured as follows: the path of the keys to the string copy config defines the copy key. For example:

```
{
  example: {
    copy: {
       title: 'Hello World'
    },
    other: 'Example Copy'
  }
}
```

This defines two copy keys and their corresponding copy:

- `example.copy.title`: 'Hello World'
- `example.other`: 'Example Copy'

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

const copy = CopyHelper.getRegisteredCopy();
console.log(JSON.stringify(copy, null, 2)); // pretty print
```

## `getRegisteredCopyForKey(key: string) : string|null`

Gets the registered copy at a given copy key, returning the copy string if one is found or `null` if one is not. Notably, this method performs significantly faster than `getRegisteredCopy`, as it only reconstructs the copy for the given key.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

function printCopy(key) {
  const copy = CopyHelper.getRegisteredCopyForKey(key);

  if (copy === null) {
    console.log('no copy found for that key');
  } else {
    console.log(copy);
  }
}
```

## `registerCopy(copy: object) : void`

Registers copy, in the same format as the return result of `getRegisteredCopy`, for use within the embedded UIs. Some important notes:

- As noted at the beginning of this document, this probably shouldn't be used in production scenarios.
- Copy is registered only locally: changes will be lost after a refresh

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

const copy = {
  example: {
    copy: {
       title: 'Hello World'
    },
    other: 'Example Copy'
  }
};

CopyHelper.registerCopy(copy);
```

## `registerCopyForKey(key: string, copy: string) : void`

Registers copy for the given copy key. Similar to `registerCopy`.

### Example

```javascript
import { getClient } from '@nextcapital/client';

const { CopyHelper } = getClient():

CopyHelper.registerCopyForKey('example.copy.title', 'Some Copy');
```