# Output

Views in Vogon should be where you generate all of your output. Whether that be JSON data for an API, error reporting, or HTML output, it should all be constructed in views.

Views should be named "view.[name].php" and placed in the "/main/view" directory or in a "/main/ext/[extension]/view" directory.

Views are probably the least complicated document type in Vogon, but by restricting output to views, it should allow projects a great deal of flexibility on how they assemble that output, and allow things like Header redirects even late in the process.