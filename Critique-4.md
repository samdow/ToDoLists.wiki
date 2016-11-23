Critique by: Julien Chien

Having the program work is great! Mine still needs work in that department, but congrats!
Echoing Michael, great job on having tests written! That exemplifies test-driven development
and it's great to see.

Regarding the start of the day in your todo list, it'd be great if it was kept somewhere
in a configuration file so the user would not need to configure the source code directly.
Then, when the program is run, it would be able to query the config file for the start of
the week (and other settings) immediately. 

For denoting priority, I liked your idea of exclamation marks (more meaning more important). As I said during class, I think instead of multiple exclamation marks like `!!!!`, it would be better to do `[number]!`, i.e. `4!`. If something is very important, it would be error-prone to eyeball the number of exclamation I need to write or have written. A number followed by a single `!` is much faster and more accurate. After adding prioritization, does that change how todo items are stored and displayed? I assume the order of display would then change, but am interested in how that would be done. The most important things would be on top? Would they be in red?

