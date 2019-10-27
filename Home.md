# Background

Welcome to the quadratic-reviewer wiki!

This tool isn't meant to replace any serious math tools or packages. Infact, if you're doing anything along these lines professionally, I'm sure you could replicate all of this functionality on an ad-hoc basis on demand.

This tool was built for use by a non developer high school student, working on a locked down laptop, with enough abstraction and comment that I could talk with them about parts of the code, but still allow them to just use the tool as required.

It was also just a simple excuse to play around a little more with matplotlib, and some high school math I hadn't visited in a while.

# Technical Stuff

## Python

This was ewritten and tested on python 3.7.  It ought to be fine on 3.6+, as I've used f strings fairly liberally.

## Testing
There is no automated testing at present.  However, the code has been manually tested on Linux (ubuntu 18.04 LTS 64 bit, Anaconda distribution) and Windows 10 (PyWin stand-alone distribution), 

The PyWin stand alone version is great as it allowed me to put it onto my child's school controlled laptop without administrative rights and still run everything correctly.

## Formatting:
I used the black formatting tool prior to commit.  
I use pylint in the editor and try to squash all warning and errors as I write.

## Editor:
I'm using VS code on most of my Linux and Windows boxes.  Idle works just fine for editing on the locked down laptop mentioned above.
