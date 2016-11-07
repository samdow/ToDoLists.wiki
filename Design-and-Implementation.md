# Language design and implementation overview

## Language design
The user will write progams in this language through a textfile. The computational 
model of this is either data interpretation or constraint satisfaction. Right now,
it is more like data interpretation because the language is just outputting the 
information that the user gave it in a different way (i.e. the language returns 
the list sorted chronologically instead of sorted by categories). However, I think
that as the language grows to add features, it will become more of constraint 
satisfaction because there may be dependencies (you can only do task X if you've done
task Y) and prioritization of tasks.

The user creates the basic data structure of categories (which is a list of tasks) by
typing in the proper syntax for a category. They will add tasks to the category's list
by having an appropriately structured task below the category. At this point, they
cannot specify control flow. However, they will hopefully be able to do that with future
features where users are able to specify dependencies and prioritization.

The input is just the textfile that the user writes and the output will be an object
pretty printed out. I want an object instead of a textfile because it will allow the user
to change the final list.

The main errors will be syntax errors, which should be solved by telling the user what
syntax the language expected.

The only other DSL close to this is Google Tasks, which just lets users create and check off
tasks. My DSL will allow for a different way of thinking about tasks (as categories
instead of chronolgically).

## Example computations
Example computations are in the Example Computations folder.

## Language implementation
An external language to allow for a more easy-to-read syntax for a user who is not necessarily
a programmer. The host language is Scala because it's really good for objects (the tasks and 
categories) and I know how to write a parser in Scala. I haven't made any major syntax
decisions yet, although I may make some as I start my parser. 

The architecture of the language is that the tasks are an object that has a due date and a name.
The categories are lists of objects with a name. So, the system takes in a list of categories
and goes through and orders the tasks in them by due date based on an enum. It then returns
this as a list of tasks.