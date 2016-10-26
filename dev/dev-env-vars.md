The following environment variables can impact Rakudo's behavior:

### RAKUDO_DEFAULT_READ_ELEMS

Defaults to 65536; the default number of characters to read on an IO::Handle

### RAKUDO_DISABLE_MULTILINE

Set to 1, will disable multiline input for the REPL

### RAKUDO_EXCEPTIONS_HANDLER

If present, the print_exception routine will use a class of that name to process the exception for output. Rakudo currently ships with Exceptions::JSON (invoked by setting this variable to "JSON"), to override the default output.

### RAKUDO_HIST

This specifies the location of the history file used by the line editor; the
default is ```~/.perl6/rakudo-history```.

### RAKUDO_LINE_EDITOR

This specifies the preferred line editor to use; valid values are ```Readline```,
```Linenoise```, and ```none```.  A value of ```none``` is useful if you want to avoid
the recommendation message upon REPL startup.

### RAKUDO_LOG_PRECOMP

If set to 1, diagnostic information about the precompilation process is emitted.