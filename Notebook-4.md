# Design notebook entry

## Last week's critique

Julien's critique was very helpful from last week. I took both his ideas about
having the day be in the configuration file and having a number followed by an
exclamation point to denote priority. Right now, users can use either a string
of exclamation points or a number followed by a single exclamation point.

## Description
This week, I modified the parser to take into account the starting day, let days
be expressed in (hopefully) any of the most common ways days are written, and 
adjusted whitespace to take care of all of this. I also added precedence to the
parser.

So, my final feature to add is a REPL loop. I want the user to have some way to
look at the output and say that they're done with a task or want to swap
two tasks.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**  
In the last couple of days, I want to make a parser for the REPL loop and implement it.

**What questions do you have for your critique partners? How can they best help
you?**  
What are some commands you think would be helpful? I figure removing tasks from the to do
list is important as well as moving things around, but are there other things that
users might want to do?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**  
This week, I spent 9 hours