The `TextFile` class allows you to read from and write into text files.

## Example

```js
const f1 = new TextFile('./README.md')
console.log(f1.readAll())
```

### TextFile.OpenMode[](#textfile-openmode "Direct link to this headline")

```js
enum TextFile.OpenMode { ReadOnly, WriteOnly, ReadWrite, Append }
```

List of modes that a file may be opened in.

The OpenMode values can be combined with the bitwise or operator.

## Available Operations[](#available-operations "Direct link to this headline")

### Constructor[](#constructor "Direct link to this headline")

```js
TextFile(filePath: string, openMode: OpenMode = TextFile.ReadOnly)
```

Opens the file at `filePath` in the given mode and returns the object representing the file.

> **Note:** The mode influences which of the operations listed below can actually be used on the file. If you open a file with `WriteOnly` mode, for example, you won't be able to `read()`. If you open the file with a writable mode, it will be created if it doesn't exist.

### atEof[](#ateof "Direct link to this headline")

```js
atEof(): boolean
```

Returns `true` if no more data can be read from the file, `false` otherwise.

### close[](#close "Direct link to this headline")

```js
close(): void
```


Closes the file. It is recommended to always call this function as soon as you are finished with the file, in order to keep the number of in-flight file descriptors as low as possible.

### filePath[](#filepath "Direct link to this headline")

```js
filePath(): string
```

The absolute path of the file represented by this object.

### readAll[](#readall "Direct link to this headline")

```js
readAll(): string
```


Reads all data from the file and returns it.

### readLine[](#readline "Direct link to this headline")

```js
readLine(): string
```

Reads one line of text from the file and returns it. The returned string does not contain the newline characters.

### setCodec[](#setcodec "Direct link to this headline")

```js
setCodec(codec: string): void
```

Sets the text codec to `codec`. The supported codecs are the same as for `QTextCodec`, for example: "UTF-8", "UTF-16", and "ISO 8859-1".

### truncate[](#truncate "Direct link to this headline")

```js
truncate(): void
```

Truncates the file, that is, gives it the size of zero, removing all content.

### write[](#write "Direct link to this headline")

```js
write(data: string): void
```
Writes `data` into the file at the current position.

### writeLine[](#writeline "Direct link to this headline")

```js
writeLine(data: string): void
```

Writes `data` into the file at the current position and appends the newline character(s).