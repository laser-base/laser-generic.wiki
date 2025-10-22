# Problem Statement

We wanted to see if there was a way to get docstrings from laser-core right into laser-generic so that help() and mkdocs output would create a "single canvas" experience for users looking for documentation instead of having to "jump" back and forth between laser-generic & laser-core, and having to keep track of which module a particular class or function to.

# Solutions

## Class Wrappers
One option was to create mostly empty subclasses. E.g., we could declare a LGLaserFrame class in laser-generic which derives from LaserFrame in laser-core. The docstrings for LaserFrame appear nicely as the doc strings for LGLaserFrame. 

One advantages of this type of approach is that one could also genuinely add new functionality to the classes that is specific and useful to laser-generic. Some disadvantages is that is forces users to think about a new datatype ("LGLaserFrame") instead of core building blocks of laser-core like "LaserFrame", and it also forces users to think about object-oriented programming (OOP) and subclassing, which may not be everyone's cup of tea.

## Re-exporting
The second option we considered was re-exporting datatypes. This is relatively simple in theory; you just import datatypes of interest in laser-generic's main __init__.py and add them to the __all__ array. This works for the help() output but for the mkdocs output, we had to learn to use the [`preload` capability](https://mkdocstrings.github.io/python/usage/configuration/general/#with-preloaded-modules). 

# Selected Solution
We have opted to go with the re-exporting approach for now. See this PR: https://github.com/InstituteforDiseaseModeling/laser-generic/pull/59

# Limitations
- The module docstrings do not get promoted.
- Datatypes/functions with names like "seed" don't seem to get promoted.