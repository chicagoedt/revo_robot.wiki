# ROS Standards (REP)

There is way to many to list, so I will just attach the link for [ROS REPs](http://www.ros.org/reps/rep-0000.html). You can use this as a reference, but we strictly go by these standards, to avoid later confusion (i.e Right or Left handed axis)

# C++

Follow the [Google Style Guide](http://google-styleguide.googlecode.com/svn/trunk/cppguide.html).

Use cpplint.py available through the guide to lint cpp code. 


# Python

Follow [PEP8](http://legacy.python.org/dev/peps/pep-0008/) for all python modules submitted to Repo!

You can use utilities like: pep8, flake8, pyflakes to satisfy this criteria

`pip install flake8`

There are plugins for most major text editors VIM, Sublime Text, etc. 

# Coding Style

Consistency is the top priority. It doesn't matter what you think is better, what matters most is that the entire team uses a consistent style. Therefore, we should all conform to the official ROS standards here (for C++). For Python, just refer to the PEP8 link.

Here's a summary (or cheat-sheet) that you should use (it's not comprehensive but should be a helpful pointer):
## Naming

* The following should be under_scored: packages, topics, files, libraries, and variables (including function arguments).
* Constants should be ALL_CAPITALS.
* Classes should be CamelCased, while functions should be camelCased. (note the first character case)
* Global variable name example: g_my_var (note g_ at beginning)
* Member variable name example: my_var_ (note trailing underscore) 

## Licenses

Please include a license statement at the beginning of every source code file. Check out the already-existing files in the repo for an example (just copy and paste them over). We use the GNU GPL license. Check out this article for Correctly Licensing.

## Formatting

* Indent each block using 2 spaces (don't use tab character).
* Braces go on their own lines.
* Use unsigned int instead of uint for portability. 

