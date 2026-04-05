```sh
mdkir build
gcc  [SOURCE_FILE] -o build/[OUTPUT_FILE] && ./buld/[OUTPUT_FILE] 
```

```sh
# the position of -o flag matters
gcc -Wall -Wextra  data_structures/c/main.c data_structures/c/vector.c -o build/main && ./build/main
```

## Compiler Flags

- `-Wall` — enables most common warnings (unused variables, missing returns, etc.)
- `-Wextra` — enables additional warnings that `-Wall` doesn't cover (unused parameters, sign comparison, etc.)
- `-o vector/main` — sets the output file name
- `-Werror` — (optional) treats warnings as errors, forces you to fix them before the code compiles