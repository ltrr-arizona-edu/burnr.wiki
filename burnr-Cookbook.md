# burnr Cookbook

The official guide to cooking with burnr.

## Table of Contents
* [Simple Recipe Template](#recipetemplate)

<a name="recipetemplate"/>
## Simple Recipe Template
_Your name (<your@emailaddress.com>)_

Short description of what your recipe will do. Keep the language simple and approachable. Don't be pedantic.

All recipes need two parts, regardless of whether you use full section-headings or not: setup and the guts.

### Setup

Describe all of the libraries you need to import, data you need to load, and functions you need to define as setup for the actual example in the recipe. Keep it short and digestible.

In general, all recipe code should be explicit rather than implicit. People should be able to reproduce your result based on what you've written in the recipe. Also, be sure your code is readable. This is paramount.

Present code blocks like this:

    library('burnr')
    
    thisIsAFunction()
    look <- 'a_variable'

You can show inline code `print('like this')`.

### The Guts (or whatever you want to name this section)

Now that everything has been setup. This is where you present your cook trick or method. Show your code and explain what you're doing and why you're doing it. Assume that the reader has a moderate understanding of R.

Remember that readers should be able to reproduce your results!