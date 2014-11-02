# Python

Python has the python style guide, or pep8: http://legacy.python.org/dev/peps/pep-0008/

tldr:
* 4 spaces for indentation
* two blank lines between top-level functions and classes 
* whitespace around operators (eg. 4 + 3 not 4+3)
* name variables in lower_case_with_underscores

It doesn't say anything about single quotes vs double quotes but the charat2 code uses double quotes, so let's stay consistent with that. 

The python guide says limit line lengths to 80 characters but that's kinda difficult sometimes so let's generally aim for 100.

The most important thing about variable names is that being descriptive is more important than being concise

Do not, for example, do this: https://github.com/MSPARP/MSPARP/blob/master/static/js/chat.js#L165

"von", "don" and "lon" were probably supposed to stand for something but fuck if i know what it is

Here are some examples of better variable names: 

https://bitbucket.org/charat/charat2/src/025eac396bf01db9f1e27873838d55982fa93877/charat2/model/__init__.py?at=master#cl-103

As a general rule, if a variable name is less than 30 characters long, don't abbreviate it

# Javascript

For javascript, use tabs instead of spaces.

Also i often use lower_case_with_underscores in my html, javascript and css rather than the traditional camelCase for consistency with the back end

Use closures. closures are cool: https://github.com/tehdragonfly/cherubplay/blob/master/cherubplay/static/cherubplay.js

Ideally you should be putting as little as possible into the global scope, that way you're less likely to collide with any other scripts on the page. Also it makes minification better because the minifier can't minify global variables

Use ===, !== etc rather than == and !=
The former doesn't do type casting and the latter does

# CSS

CSS is generally better than javascript and stuff in terms of being organised, but only because there's usually less of it.

With larger stylesheets it's best to put it into sections and have a table of contents at the start so everyone knows where everything is.

This is one Mystic Dragonfly did on his placement year: http://www.greatbritishlife.co.uk/cmlink/national_gbl_stylesheet_refactored_240614_1106_7_41166 (take particular note of line 3558 and lines 3561-3752).

Some Useful links: 
* http://caniuse.com/
* http://www.w3schools.com/css/css_intro.asp

# HTML

still to come