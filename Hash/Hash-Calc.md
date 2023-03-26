The `nhash hash calc` command is used to calculate hash fingerprints of a given text or file. This command supports a variety of hash algorithms, including MD5, SHA-1, SHA-256, SHA-384, SHA-512, SHA-3, Blake2b, and Blake2s.

## Usage
```shell
nhash hash calc [<text>] [options]
```
The `text` argument is optional, and the user can provide a filename instead with the `--file` option. The hash algorithm can be specified with the `--type` option, which defaults to All to calculate all available hash types. The generated hash can be converted to lowercase using the `--lower` option.

The output can be written to a file using the `--output` option. If this option is not provided, the output will be printed to the console.

## Options
* `--file`: Filename to calculate hash.
* `--lower`: Generate hash in lowercase.
* `--type`: Hash algorithm to use (MD5, SHA-1, SHA-256,...). The default value is `All`.
* `--output`: Filename to write the output to.

## Examples
1. Calculate MD5 hash of a string:
```shell
nhash hash calc "Hello World" --type md5
```

2. Calculate SHA-256 hash of a file:
```shell
nhash hash calc --file /path/to/file --type sha256
```

3. Calculate all available hash types of a file and write the output to a file:
```shell
nhash hash calc --file /path/to/file --output /path/to/output/file
```