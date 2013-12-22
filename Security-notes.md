Web programming can be tricky - there are many ways in which attackers can find holes in a system, the application is accessible to anyone on the web. Rails has a number of defaults to mitigate this, but as a developer, you still need to be aware.

Some notes and links.

## Lists
* [Rails cheat sheet](https://www.owasp.org/index.php/Ruby_on_Rails_Cheatsheet) at OWASP
* [Rails insecure defaults](http://blog.codeclimate.com/blog/2013/03/27/rails-insecure-defaults/) (2013)

## Specific issues
* [Don't pass](http://brakemanscanner.org/docs/warning_types/redirect/index.html) arbitrary URLs to `redirect_to`

## Check!
* [Brakeman](http://brakemanscanner.org/) security scanner for Rails source code
