The `Environment` object offers access to the system environment or process environment.

## Example

```js
const env = Environment.currentEnv()
console.log(env)
```

## Available Operations[](#available-operations "Direct link to this headline")

### currentEnv[](#currentenv "Direct link to this headline")

```js
Environment.currentEnv(): { [key: string]: string; }
```

Returns the environment of the current context as an object whose properties are the environment variables.

### getEnv[](#getenv "Direct link to this headline")

```js
Environment.getEnv(key: string): string
```

Tries to find a variable with the given name in the current context's environment and returns its value. If no such variable could be found, `undefined` is returned.

### putEnv[](#putenv "Direct link to this headline")

```js
Environment.putEnv(key: string, value: string): void
```

Sets the value of the environment variable with the given name in the build or run environment.

### unsetEnv[](#unsetenv "Direct link to this headline")

```js
Environment.unsetEnv(key: string): void
```

Unsets the environment variable with the given name from the build or run environment.
