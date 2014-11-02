Mystic Dragonfly: python has the python style guide, or pep8: http://legacy.python.org/dev/peps/pep-0008/
Mystic Dragonfly: tldr:
Mystic Dragonfly: 4 spaces for indentation, two blank lines between top-level functions and classes, whitespace around operators (eg. 4 + 3 not 4+3), name variables in lower_case_with_underscores
Mystic Dragonfly: it doesn't say anything about single quotes vs double quotes but i've been using double quotes in the charat2 code so it's best to stay consistent with that
Mystic Dragonfly: it says limit line lengths to 80 characters but that's kinda difficult sometimes so i generally aim for 100
Mystic Dragonfly: the most important thing about variable names is that being descriptive is more important than being concise
Mystic Dragonfly: do not, for example, do this: https://github.com/MSPARP/MSPARP/blob/master/static/js/chat.js#L165
Bidoof: hahaha
Mystic Dragonfly: "von", "don" and "lon" were probably supposed to stand for something but fuck if i know what it is
Mystic Dragonfly: here are some examples of better variable names: https://bitbucket.org/charat/charat2/src/025eac396bf01db9f1e27873838d55982fa93877/charat2/model/__init__.py?at=master#cl-103
Mystic Dragonfly: as a general rule, if a variable name is less than 30 characters long, don't abbreviate it
Dmitri Dracul.: http://gyazo.com/612b14f2f831f905e67f8d19c1a7923d
Mystic Dragonfly: oooooh
Mystic Dragonfly: my recommendations for javascript are pretty similar although in the past i've used tabs instead of spaces
Mystic Dragonfly: if you want we can have an argument about which to use in newparp's javascript
Mystic Dragonfly: it doesn't really matter though because it all gets minified and shit
Mystic Dragonfly: also i often use lower_case_with_underscores in my html, javascript and css rather than the traditional camelCase for consistency with the back end
[ | Edited 12:39:26 PM] Mystic Dragonfly: (and because 2006 dragonfly thought camel case was really cool and i'm automatically disgusted by all of my 16 year old self's opinions)
Mystic Dragonfly: use closures. closures are cool: https://github.com/tehdragonfly/cherubplay/blob/master/cherubplay/static/cherubplay.js
Mystic Dragonfly: ideally you should be putting as little as possible into the global scope, that way you're less likely to collide with any other scripts on the page
Mystic Dragonfly: also it makes minification better because the minifier can't minify global variables
Mystic Dragonfly: use ===, !== etc rather than == and !=
Mystic Dragonfly: the former doesn't do type casting and the latter does