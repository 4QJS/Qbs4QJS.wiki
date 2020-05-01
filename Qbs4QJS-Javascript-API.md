The javascript API closely follows the [Qbs services](https://doc.qt.io/qbs/list-of-builtin-services.html), and should work just the same.

It's made up of these classes & objects:

- [BinaryFile](BinaryFile) - class allows you to read from and write into binary files.
- [Environment](Environment) - object offers access to the system environment or process environment.
- [File](File) - object offers limited access to the file system for operations such as copying or removing files.
- [FileInfo](FileInfo) - object offers various operations on file paths, such as turning absolute paths into relative ones, splitting a path into its components, and so on.
- [Process](Process) - class allows you to start processes, track their output, and so on.
- [TemporaryDir](TemporaryDir) - class manages a unique directory for temporary use.
- [TextFile](TextFile) - class allows you to read from and write into text files.
