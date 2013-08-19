# Purpose
Based on https://github.com/pydata/pandas/pull/4404#issuecomment-22864665 this shall gather comments from contributors to imporve the process or give better advice.

The aim is to make it easier for 

* core developers give advice & accept new code contributions.
* the contributors to find a easy way in for quick and effiecient bug-fixes or feature additions

While some may be applicable to general programming, there are things that directly relate to pandas.

* PR = pull request
* core developers = person contributing on very high frequency & with high familarity with code and processes
* contributors = occasional contributor, maybe from specific domain, contributing bug-fixes, features or documentaion with low frequency, may even not be a every day programmer (e.g. programming scientists or engineer using pandas for data processing, only) and looks at things from a end-user perspective.


# Pandas Development & Release Process

## Git

## Testing

* are there any requirements on how I my test shall look like?
 * the way define the expected result?
 * Is it ok
* What could be the reason why tests do not run 

## Travis

* Setup of travis at first place needs several trials:
 * Where do I need change the settings at github configuration or travis configuration for the thing to pick up changes
 * Why do I need a travis file in my repo if it's already in the head repository?

## Documentation

* Is Travis also building the docs before recommending for merge?
* Is there a builder that could be used to test the docs?

## Workflow

* What is a typical workflow on my local fork?
* Shall I work in a virtualenvironment?
* Shall I work in a virtualenvironment and then copy my changes over into a clean local fork of my own repo?
* How will be responsible for evaluating my PR?

## Criteria for PR

* What are the criteria for acceptance of a PR?
 * Do I need to file an issue first?
 * What goes beyond the scope?

## Coding Style 

* What level of source commenting is accepted?

## Debugging

* How do I debug well without adding print statements allover in the code? (see below regarding the commenting)
* Would a logger hoock be a solution?

# Pandas Library 

## Source Comments

* It would be nice to add more source comments to quickly understand the context when chimming in to fix a certain issue

## Testing

* Test functions shall have a 1-line docstring to know what (which behaviour) is intended to be tested with it.
* Dataframes and data have often many properties. What is the level of detail that shall be considered for testing?
* Shall I consider possible conercases of my implementation and also implement these into my tests?

## Complexity

* Some core modules (e.g. io/parsers.py) seem to have grown into very high complexity. It is very time consuming to find out what is done where just for fixing a small bug.
 * a splitting into several modules would be good
 * more in-code comments telling why something is done and under which condition and for what expected result.


## Docstrings

* even internal funcions shall have a simple 1-line docstring

