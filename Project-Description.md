# Project description

## Motivation
The idea of the project is that when ordering lists chronologically, it's easy to miss items as you have to think back and forth between all the categories. When putting to-do lists together by categories, on the other hand, it's hard to see it as a cohesive to-do list instead of multiple to-do lists that you need to juggle. In other words, it's easier to write but harder to use. So, this DSL will take programs that are categories with tasks and will output a master to-do list that puts all the smaller, category to-do lists together based on time. These larger lists are far easier to use because it's based on time.

A DSL is the right solution for this problem because it allows for a lot of flexibility between users so that users can choose how long they want their to-do list to be and easily move tasks around a to-do list or get many options of what their final to-do list could look like.

## Language domain
The language domain is to-do lists and the audience would be people who use to-do lists to organize their plans. Right now, products like Tasks on Google Calendar allow users to make a to-do list and move them around, however they don't allow users to make multiple to-do lists for categories and merge them. It also makes it somewhat cumbersome to delete a task.

## Language design
The design of this language is categorized to-do lists in a clean language for non-programmers. A program would be a text file with categories and tasks for each category in a simple and formulaic language. It will output a to-do list that is chronological rather than categorized. The main error would be syntax errors if the program did not follow the expectations of categories and tasks or if the tasks were formatted the wrong way. Hopefully the language would communicate the error with error messages that are clear and understandable to a non-programmer.
