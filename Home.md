## Welcome to the nli-go wiki!

nli-go is a library, written in Go, that provides a natural language interface to databases. It is in fact just my hobby-project, but I am trying hard to make this the best nli system ever created!

For years to come, this system is not easy to use, not present for production, and not very robust either. Still, if you really need an nli, it may be worth your trouble to learn it. I think it's pretty cool.

## Purpose

This library helps a developer to create a system that allow end-users to use plain English / French / German to interface with a database. That means that an end user can type a question like

>  How many children had Lord Byron?

and the library looks up the answer, and formats the result, also in natural language:

> He had 2 children.

Every part of the system is configurable.

## Main parts

The system consists of the following main parts:

### Tokenizer

The tokenizer splits a raw line of text in "words" or tokens. A token is either a string of letters/digits, or any other character. All whitespace is discarded.

For example, the sentence

> Was Lady Lovelace Lord Byron's daughter?

is split into

> Was,Lady,Lovelace,Lord,Byron,',s,daughter,?



### Parser

