The bulk of configuration is done in config.h. Here you can edit things like keybindings, how certain functions behave, and how many memory banks are available to store values off the stack. If you have not yet run `make`, config.h will not exist. Run `cp config.def.h config.h` to create it.

# Editing keybindings

All keys are referenced with their ncurses bindings. See the [This reference page](https://www.gnu.org/software/guile-ncurses/manual/html_node/Getting-characters-from-the-keyboard.html) for a full list of available keycodes. Printable characters are used directly, ie 'a' for a.

There are 2 sets of keybindings. Keys that are used directly by the UI are set as `#define` statements.
For example:

`#define K_EXIT KEY_F(10)`

sets the key for exiting RepoCalc to F10. 

All other keys are bound in the `keys []` initializer list. For example, the line:

`{ '+', fn_add, {0} },`

binds the + key to the add operation. You can add, alter, or remove any combination of keys and functions by editing this list.

Some functions may require one or more additional parameters to control their behavior. For example, in the line:

`{ KEY_F(1), rcl, {.bankno=0} },`

setting .bankno to 0 tells the recall function to recall from bank 0. A function can accept any number of additional parameters this way; for a custom function simply add the needed parameter to the Arg struct in structs.h and set the value in the keys list. If no parameters are used, set the field to {0}. 

# Custom Functions

There are 2 files in the project, customfuncs.h and customfuncs.c, that you can use to add a custom function to RepoCalc. They contain an example custom function that implements hyperbolic sine.

If you require an extra parameter to tell your function how to behave, add it as a field in the Args struct in structs.h. You can then access it using arg->*field_name*. 




