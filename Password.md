`nhash password` is a sub-command of nHash tool used to generate a random password with various options such as password length, prefix, suffix, and character set.

### Usage
```shell
nhash password [options]
```

### Options
* `--no-upper`: Exclude uppercase characters (A-Z) from the password. The default value is False.
* `--no-lower`: Exclude lowercase characters (a-z) from the password. The default value is False.
* `--no-number`: Exclude numbers (1234567890) from the password. The default value is False.
* `--no-special`: Exclude special symbols (*$-+?_&=!%{}/) from the password. The default value is False.
* `--custom <custom>`: Specify custom characters for the password. If this option is selected, all other character set options will be removed.
* `--length <length>`: Specify the password length. The default value is 16.
* `--prefix <prefix>`: Specify a prefix for the password.
* `--suffix <suffix>`: Specify a suffix for the password.
* `--output <output>`: Specify the output file name to write the generated password.
* `-?, -h, --help`: Display the help and usage information.

Note that all options are optional and the default values are set to generate a password that includes all character sets (uppercase letters, lowercase letters, numbers, and special characters) and has a length of 16 characters.

### Examples
Generate a random password with a length of 12 characters, including uppercase letters, lowercase letters, and numbers:
```shell
nhash password --length 12 --no-special
```

Generate a random password with a length of 8 characters, including only uppercase letters:
```shell
nhash password --length 8 --no-lower --no-number --no-special
```

Generate a random password with a custom character set and a length of 10 characters:
```shell
nhash password --custom abc123 --length 10
```

Generate a random password with a length of 20 characters and a prefix and suffix:
```shell
nhash password --length 20 --prefix "nHash-" --suffix "-2023"
```