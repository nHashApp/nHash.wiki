`nhash` is a command-line tool that provides various text utilities, including `JSON` tools. The json sub-command allows you to process JSON text, convert it to other formats, and print it in a pretty or compact format.

## Usage
```shell
nhash text json [<text>] [options]
```

## Arguments
* `<text>`: JSON text for processing.

## Options
* `--print <Compact|Pretty>`: Print the JSON representation in a pretty or compact format.
* `--file <file>`: File name for reading JSON from.
* `--convert <JSON|XML|YAML>`: Convert the JSON text to other formats (YAML or XML).
* `--output <output>`: File name for writing the output.
* `-?, -h, --help`: Show help and usage information.

## Examples
1. Process JSON text:
```shell
nhash text json '{"name": "John Doe", "age": 30}'
```

2. Read JSON from a file:
```shell
nhash text json --file data.json
```
3. Convert JSON to YAML:
```shell
nhash text json '{"name": "John Doe", "age": 30}' --convert YAML
```

4. Write the output to a file:
```shell
nhash text json '{"name": "John Doe", "age": 30}' --output output.txt
```

5. Print pretty JSON representation:
```shell
nhash text json '{"name": "John Doe", "age": 30}' --print Pretty
```

6. Print compact JSON representation:
```shell
nhash text json '{"name": "John Doe", "age": 30}' --print Compact
```