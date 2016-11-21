We were talking about possible ways to have an interactive todo list in which the user could mark items completed.  Here was the example I was thinking about but having trouble expressing.

```
[username] $./todos my_todo_list.txt
 Welcome to todo list generator!
 I found an existing saved todo list from 2 days ago. Would you like to:
   (1) Overwrite this todo list with my_todo_list.txt
   (2) Load this existing todo list
>> 2
 Loaded existing saved todo list.
 Your todos are:
  * Do hw1 !    due Tuesday
  * Do hw2 !!!  due Thursday
  * Do hw3 !    due Friday

 Would you like to:
   (1) Mark an item completed
   (2) Save and quit
>> 1
 Which item would you like to mark as completed?
   (1) hw1
   (2) hw2
   (3) hw3
>> 1
 Nice work!
 Your todos are now:
  * Do hw2 !!! due Thursday
  * Do hw3 !   due Friday

 Would you like to:
   (1) Mark an item completed
   (2) Save and quit
>> 2
 Thanks for using todo lists.
 Todo list saved.  Bye!

[username] $
```
My thought was that when the user selects `Save and quit` the program would serialize the current IR of the todo list to some hidden file like `todo_list_saved.txt` in the current directory and it will look for this file the next time the user runs the `todo` program.