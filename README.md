# Simple UNIX Shell (`hsh`)

Custom POSIX-style UNIX command-line interpreter written from scratch in C for Linux, featuring custom input reading (`_getline`), tokenization (`_strtok`), PATH resolution, process management (`fork` / `execve` / `wait`), and built-in commands (`env`, `exit`).

## Implemented Features

- **Interactive & Non-Interactive Modes:** Supports TTY prompt loops as well as piped scripts and batch commands.
- **Process Creation & PATH Lookup:** Resolves executable commands via `PATH` (`nopath`) and spawns child processes with `fork`, `execve`, and `wait`.
- **Custom String & Buffer Helpers:** Implements `_getline`, `_strtok`, `_realloc`, `_getenv`, `_strdup`, and `_memcpy` to minimize reliance on higher-level helpers.
- **Built-in Commands:** Handles built-in `env` inspection and `exit` handling.
- **Memory-Checked in Valgrind:** Verified for heap allocations and clean teardown during execution.

## Project Structure

```text
simple_shell/
├── shell.c        # Entry point and interactive/non-interactive loop
├── shell.h        # Shared structs, prototypes, and system headers
├── execution.c    # Process forking, execve dispatch, and status handling
├── shellutil.c    # Built-ins, PATH resolution, and environment helpers
├── utilities1.c   # String helpers (_strlen, _strcmp, _strcpy, _strcat)
├── utilities2.c   # Custom _getline, _strtok, and _realloc implementations
├── TEST_SUITE/    # Automated shell regression scripts (checker.bash)
├── AUTHORS
└── LICENSE
```

## Build, Run & Memory Check

```bash
git clone https://github.com/tahaaa22/simple_shell.git
cd simple_shell
gcc -Wall -Werror -Wextra -pedantic -std=gnu89 *.c -o hsh

# Interactive mode
./hsh

# Non-interactive piped mode
echo "ls -la" | ./hsh

# Valgrind leak check
valgrind --leak-check=full ./hsh
```

To run the bundled shell test suite:

```bash
cd TEST_SUITE
./checker.bash ../hsh
```

## Authors

- [Ahmed Wis](https://github.com/tahaaa22)
- Basem El-Galfy

## License

Released under the [MIT License](LICENSE).
