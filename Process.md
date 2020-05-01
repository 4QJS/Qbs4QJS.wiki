The `Process` class allows you to start processes, track their output, and so on.

## Example

```js
const ls = new Process()
ls.start('ls', ['-al', '/tmp/'])
ls.waitForFinished()
const c = ls.exitCode()
const o = ls.readStdOut()
ls.close()
console.log(c, o)
```

## Available Operations[](#available-operations "Direct link to this headline")

### Constructor[](#constructor "Direct link to this headline")

```js
Process()
```

Allocates and returns a new Process object.

### close[](#close "Direct link to this headline")

```js
close(): void
```

Frees the resources associated with the process. It is recommended to always call this function as soon as you are finished with the process.

### closeWriteChannel[](#closewritechannel "Direct link to this headline")

```js
closeWriteChannel(): void
```

Schedules the stdin channel of process to be closed. The channel will close once all data has been written to the process. After calling this function, any attempts to write to the process will do nothing. See `QProcess::closeWriteChannel()` for more details.

### exec[](#exec "Direct link to this headline")

```js
exec(filePath: string, arguments: string[], throwOnError: boolean): number
```

Executes the program at `filePath` with the given argument list and blocks until the process is finished. If an error occurs (for example, there is no executable file at `filePath`) and `throwOnError` is true, then a JavaScript exception will be thrown. Otherwise (the default), -1 will be returned in case of an error. The normal return code is the exit code of the process.

### exitCode[](#exitcode "Direct link to this headline")

```js
exitCode(): number
```

Returns the exit code of the process. This is needed for retrieving the exit code from processes started via `start()`, rather than `exec()`.

### getEnv[](#getenv "Direct link to this headline")

```js
getEnv(varName: string): string
```

Returns the value of the variable `varName` in the process' environment.

### kill[](#kill "Direct link to this headline")

```js
kill(): void
```

Kills the process, causing it to exit immediately.

### readLine[](#readline "Direct link to this headline")

```js
readLine(): string
```

Reads and returns one line of text from the process output, without the newline character(s).

### atEnd[](#atend "Direct link to this headline")

```js
atEnd(): boolean
```

Returns true if there is no more data to be read from the process output, otherwise returns false.

### readStdErr[](#readstderr "Direct link to this headline")

```js
readStdErr(): string
```

Reads and returns all data from the process' standard error channel.

### readStdOut[](#readstdout "Direct link to this headline")

```js
readStdOut(): string
```

Reads and returns all data from the process' standard output channel.

### setCodec[](#setcodec "Direct link to this headline")

```js
setCodec(codec)
```

Sets the text codec to `codec`. The codec is used for reading and writing from and to the process, respectively. The supported codecs are the same as for `QTextCodec`, for example: "UTF-8", "UTF-16", and "ISO 8859-1".

### setEnv[](#setenv "Direct link to this headline")

```js
setEnv(varName: string, varValue: string): string
```

Sets the value of variable `varName` to `varValue` in the process environment. This only has an effect if called before the process is started.

### setWorkingDirectory[](#setworkingdirectory "Direct link to this headline")

```js
setWorkingDirectory(path: string): void
```

Sets the directory the process will be started in. This only has an effect if called before the process is started.

### start[](#start "Direct link to this headline")

```js
start(filePath: string, arguments: string[]): boolean
```

Starts the program at `filePath` with the given list of arguments. Returns `true` if the process could be started and `false` otherwise.

> **Note:** This call returns right after starting the process and should be used only if you need to interact with the process while it is running. Most of the time, you want to use `exec()` instead.

### terminate[](#terminate "Direct link to this headline")

```js
terminate(): void
```

Tries to terminate the process. This is not guaranteed to make the process exit immediately; if you need that, use `kill()`.

### waitForFinished[](#waitforfinished "Direct link to this headline")

```js
waitForFinished(timeout: number): boolean
```

Blocks until the process has finished or `timeout` milliseconds have passed (default is 30000). Returns true if the process has finished and false if the operation has timed out. Calling this function only makes sense for processes started via `start()` (as opposed to `exec()`).

### workingDirectory[](#workingdirectory "Direct link to this headline")

```js
workingDirectory(): string
```

Returns the directory the process will be started in.

### write[](#write "Direct link to this headline")

```js
write(data: string): void
```

Writes `data` into the process' input channel.

### writeLine[](#writeline "Direct link to this headline")

```js
writeLine(data: string): void
```

Writes `data`, followed by the newline character(s), into the process' input channel.
