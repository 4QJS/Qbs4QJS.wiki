The `TemporaryDir` class manages a unique directory for temporary use.

## Example

```js
const tempDir = new TemporaryDir()
console.log(tempDir.path())
if (!tempDir.remove()){
  console.log('Could not remove temp-dir')
}
```

## Available Operations[](#available-operations "Direct link to this headline")

### Constructor[](#constructor "Direct link to this headline")

```js
TemporaryDir()
```

Allocates and returns a new TemporaryDir object. This method creates the temporary directory.

### isValid[](#isvalid "Direct link to this headline")

```js
isValid(): boolean
```

Returns `true` if the temporary directory was created successfully.

### path[](#path "Direct link to this headline")

```js
path(): string
```

Returns the path to the temporary directory. Empty if the temporary directory could not be created.

### remove[](#remove "Direct link to this headline")

```js
remove(): boolean
```

Removes the temporary directory, including all its contents. Returns `true` if removing was successful. It is recommended to always call this function as soon as you are finished with the temporary directory. The directory will not be removed automatically.
