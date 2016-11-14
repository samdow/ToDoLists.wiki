# Design notebook entry

## Last week's critique

Julien's critique was very helpful. He not only helped point out specific 
ways to test my program, specifically by testing different parts of user experience 
and number of keystrokes. He also pointed out another DSL in this domain that's 
slightly different from mine, but much closer to mine than the DSLs that I had found. 
It was good to look through there to see the design decision that they had made and 
where their focus was.

Julien was also helpful in offering an outside perspective as to what my main focus
should be for adding features.

## Description
This week was a productive struggle. I have figured out an initial grammar for my syntax
as well as started on the parser. In fact, I think I may be almost done with my parser,
but when I went to write tests they all passed (which is good), but when I wrote a test
meant to fail, it also passed so I now question the validity of the parser tests.

Additionally, I was uncertain how to run it and was running out of time to figure it out
from piconot. So, I was not able to run it on a full test. Right now, my prototype for
this week is just the IR, although there's a very small chance that I could get the
parser running before class tomorrow.

On a more positive note, my syntax is as such (all spaces are ignored, but tabs and new 
lines are not):
```
CategoryName:
    Task1Name due Day1
    Task2Name due Day2

```
Essentially, each category has a name and underneath that category is a list of tasks, that
work as the name of the task, the word "due" and a day. Each task must be tabbed in (though
I am working on making it be a tab or space. Right now, it's easier to have spaces be
ignored all together and tabs be not). Categories must end with an extra line of space,
though I may take that out.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**
The most pressing issue is making sure that my parser works and I know how to build my
program. 

**What questions do you have for your critique partners? How can they best help
you?**
I believe that my problems are either in build.sbt or project because those define how
everything is put together. If you happen to see anything weird in those two, I would
appreciate hearing about that.

More in general, I would really appreciate what you think of this syntax. Is it good that
tasks must be on a separate indent level than categories? Should categories require an extra
line after they're done or not? Is there a more natural terminator? Any suggestions on the syntax
would be widely appreciated.

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
This week I only spent about 6 hours, which definitely contributed to my problems because
I did not leave myself the time to fail and come back to it after consulting different
resources.