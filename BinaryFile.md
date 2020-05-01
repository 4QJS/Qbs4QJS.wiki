The `BinaryFile` class allows you to read from and write into binary files.

## Example

```js
const f1 = new BinaryFile('./good.bin', BinaryFile.WriteOnly)
f1.write('o hai!')
```


### OpenMode[](#binaryfile-openmode "Direct link to this headline")

```js
enum BinaryFile.OpenMode { ReadOnly, WriteOnly, ReadWrite }
```

List of modes that a file may be opened in.

The OpenMode values can be combined with the bitwise or operator.

## Available operations[](#available-operations "Direct link to this headline")

### Constructor[](#constructor "Direct link to this headline")

```js
BinaryFile(filePath: string, openMode: OpenMode = BinaryFile.ReadOnly)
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

### size[](#size "Direct link to this headline")

```js
size(): number
```

Returns the size of the file (in bytes).

### resize[](#resize "Direct link to this headline")

```js
resize(size: number): void
```

Sets the file `size` (in bytes). If `size` is larger than the file currently is, the new bytes will be set to 0; if `size` is smaller, the file is truncated.

### pos[](#pos "Direct link to this headline")

```js
pos(): number
```

Returns the position that data is written to or read from.

### seek[](#seek "Direct link to this headline")

```js
seek(pos: number): void
```

Sets the current position to `pos`.

### read[](#read "Direct link to this headline")

```js
read(size: number): number[]
```

Reads at most `size` bytes of data from the file and returns it as an array.

### write[](#write "Direct link to this headline")

```js
write(data: number[]): void
```

Writes `data` into the file at the current position.
