nHash is a command-line tool for hashing files and strings in Linux. This guide will help you get started with nHash and show you how to use its various features.

### Installation
To use nHash, you must first download and install it on your Linux system. The easiest way to do this is by downloading the latest release from the [releases page](https://github.com/nHashApp/nHash/releases/latest) and extracting the binary to your preferred location.

<!-- Alternatively, you can build nHash from source by cloning the repository and running the make command. -->

<!--
shell
Copy code
$ git clone https://github.com/username/nhash.git
$ cd nhash
$ make
-->

### Basic Usage
Once you have installed nHash, you can start using it to hash files and strings. Here are some basic examples to get you started.

To hash a file, use the nhash file command followed by the path to the file. By default, nHash will use the SHA-256 algorithm.

```bash
$ nhash file /path/to/file
```

You can specify a different hashing algorithm using the -a or --algorithm option, followed by the algorithm name.

css
Copy code
$ nhash file /path/to/file --algorithm sha1
To hash a string, use the nhash string command followed by the string you want to hash.

c
Copy code
$ nhash string "hello world"
You can also pipe input into nHash using the standard Linux pipe operator.

php
Copy code
$ echo "hello world" | nhash string
Command Options
nHash provides various options that you can use to customize its behavior. Here are some of the most commonly used options.

-a, --algorithm: Specifies the hashing algorithm to use.
-o, --output: Writes the output to a file instead of printing it to the console.
-h, --help: Displays the help message and exits.
Conclusion
nHash is a powerful tool for hashing files and strings in Linux. With its easy-to-use command-line interface and support for multiple hashing algorithms, it's an essential tool for any developer or system administrator.