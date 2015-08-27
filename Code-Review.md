# Code Review

## Goals

The goal of this project is to conduct a full, module by module, class by class, review of the Aqsis code. It will be conducted in several stages.

1. Automate the Doxygen documentation generation
2. Perform a one off astyle'ing of the aqsis codebase.
3. Identify and document desirable/undersirable coding practices, this will be an ongoing process
4. Perform a file by file check of the codes adherence to the above documented practices. Annotate, via doxygen, any points in the code that need reviewing. Maintain a file by file review status, preferably in the files themselves, or on the wiki.
5. Fix documented issues, update the files/objects status to reflect it's level of review.

Ideally the outcome of the project will be…

1. Cleaner, safer code which adheres to a documented coding standard.
2. High quality in-tree documentation via Doxygen,
3. A document describing the Aqsis coding style.
4. A set of practices and procedures for commits to the Aqsis tree.

## Tools

To ensure a thorough and methodical approach we will need to consider a proper strcutured approach to doing the review and should probably consider where extra tools might help.

Certainly some level of in-module information about the state of the code in respect of the review is going to be needed, and maintaining this is going to be a non-trivial task which will impact the patch submissions process.

Some tools that may be able to form the basis of the review process are shown below. Regardless of tools, a rigidly defined process for reviewing and using the tools is still going to be required…

* [JCR](http://jcodereview.sourceforge.net/) - Not restricted purely to java, web based, requires python and postgres.
* [VIM Scripts](http://www.vim.org/scripts/script_search_results.php?keywords=review&script_type=&order_by=rating&direction=descending&search=search) - A search that finds some potentially useful VIM scripts that could form the beginning of a more process oriented approach.

## Style Guide

Below is a table _(err… well, maybe one day)_, containing specific aspects of coding style which the Aqsis code base should conform to.

* Code formatting - via A-Style
* [Exception usage and handling]() - We need a consistent, standardized approach to using exceptions
* [Type usage]() - use of Aqsis typedefs, correct signed vs. unsigned usage, correct use of integer and floating point types
* [String usage]()
* [Logging]() - Make sure the logging sub system is being used, and that log message are at a suitable priority
* Default case in switch statements - Make sure it does the right thing - (ignore, exception, log, whichever is relevant)
* [Useful destructors]()
* Correct `boost::shared_ptr`/`weak_ptr` usage
* Perhaps additional `typedefs` to better integrate external types such as `boost::shared_ptr`

