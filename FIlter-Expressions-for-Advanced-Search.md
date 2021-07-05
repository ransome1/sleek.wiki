# Overview

This page describes an *advanced search* feature which can be used in the sleek search bar (and perhaps in other ways in the future). If the text you type in the search bar is not a well-formed filter expression, sleek will try to search for exactly what you typed as a literal string match.  The remainder of this page describes the filter expressions in detail.

# Quick Start

Here are some examples of filter expressions that you can type.  Go ahead and experiment on your own!

```
+bills and due < tomorrow
pri=A and due and +
(A) or due:2021-06
"some words in the todo" and +bugs
@home or (@work and priority < D and due < today+3b)
@home and +bills
not complete and !+
```
The `+` begins a project name and the `@` begins a context name, just as in a todo.txt task.
The `"` string lets you specify a literal text match on the text of the todo.  You can also use a single-quoted string, or even a JavaScript regular expression like `/[a-zA-Z][0-9]+.*/`.

Don't be concerned if you see no matches while you are typing your filter expression.  If the filter expression is not syntactically correct, there may be no matches until you complete the expression.  Sleek will try to keep the last valid query if you continue to type.  So for instance, if you type `+bills and pr` that is not valid, but sleek will continue to show the result of the expression `+bills` until you reach another valid query like `+bills and pri > A`.  (This could be a little confusing or surprising, and we are working on ideas to give you more feedback about the query as you type it.)

The remainder of this page goes through all of the features of the filter expression language in detail.  You don't necessarily have to read any or all of this to use the filter expressions, but all of the details should be here if you need to know them.

# Syntax Rules

## Logical Operators

A filter expression is a `logical` expression whose value must ultimately be a boolean (true or false) to decide whether the expression matches or not.  Sub-expressions can be combined with the three boolean operators `or`, `and`, and `not` to build bigger expressions.
Each of these operators has three names so that you can use whichever ones seem most natural to you:

* `or` can also be specified as `OR` or as `||`.
* `and` can also be specified as `AND` or as `&&`.
* `not` can also be specified as `NOT` or as `!`.

Logical expressions can also be parenthesized to control the order of evaluation.  OR has the weakest precedence, AND the next stronger precedence, and NOT the strongest precedence.  Examples of logical expressions:

* `(+bills or +errands) and @home and not complete`
* `due <= today && !priority`

The logical operators are used to combine lower-level values, each of which results from one of:

* project match
* context match
* due date comparison
* priority comparison
* literal text match
* regular expression match

Each of these will be described in more detail in the following sections.

## Project Match

* The symbol `+` introduces a project match.  By itself, the `+` matches any todo with a project.
* `+bi` will match any todo with a project that contains the sub-string `bi`.
* `+"big"` or `+big"` specifies an exact match, so it will match the project `big` but not any longer project name like `bigtask`.

## Context Match

* The symbol `@` introduces a context match.  By itself, the `@` matches any todo with a context.
* `@ho` will match any todo with a context that contains the sub-string `ho`.
* `@"home"` or `@home"` specifies an exact match, so it will match the context `home` but not any longer context name like `homeland`.

## Due Date Comparison

to be written

## Priority Comparison

The expression `priority` will match any todo with a priority, and the expression `priority <= B` will match any todo with priority A or B.  You can also use the `==`, `!=`, `<`, `>`, or `>=` operators, and any letter from `A` to `Z`.

to be written

## Literal Text Match

to be written

## Regular Expression Match

to be written

## More Examples

For the examples below, assume that you have the following lines in your todo.txt file:

```
pay the rent due:2021-06-30 rec:+1m +bills @computer
add a new feature to sleek +improvement +sleek +big
buy some fresh+big carrots @grocery due:2021-07-15
paint the house +bigtask
```

## Searching for Projects and Contexts

You can type a `+` to begin searching for a project.  As you type, you should see all projects that contain the letters you have typed so far.  After you type `?+bi` you would see the following matches:

```
pay the rent due:2021-06-30 rec:+1m +bills @computer
add a new feature to sleek +improvement +sleek +big
paint the house +bigtask
```

Note that the word `big` in the "carrots" todo was not matched.  With the plus sign, only projects will match.  If you type one more letter to get `?+bil`, you would see the following matches:

```
pay the rent due:2021-06-30 rec:+1m +bills @computer
```

In case you want to match exact project names, not just the prefix, you can use a `"`.  For example, if you want to match the project `big` but not `bigtask`, you could type `?+big"` (or `?+"big"` if you like).

```
add a new feature to sleek +improvement +sleek +big
```

The same rules apply to matching contexts, just substituting `@` instead of `+`.  For example, if you type `?@om` the following tasks will match:

```
pay the rent due:2021-06-30 rec:+1m +bills @computer
```





