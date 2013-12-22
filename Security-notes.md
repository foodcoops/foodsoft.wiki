Web programming can be tricky - there are many ways in which attackers can find holes in a system, the application is accessible to anyone on the web. Rails has a number of defaults to mitigate this, but as a developer, you still need to be aware.

Some notes and links.

## Lists
* [Rails security guide](http://guides.rubyonrails.org/security.html) (Rails guide)
* [Rails cheat sheet](https://www.owasp.org/index.php/Ruby_on_Rails_Cheatsheet) at OWASP
* [Rails insecure defaults](http://blog.codeclimate.com/blog/2013/03/27/rails-insecure-defaults/) (2013)

## Specific issues
* [Don't pass](http://brakemanscanner.org/docs/warning_types/redirect/index.html) arbitrary URLs to `redirect_to`
* Don't put config in code - [not the `secret_token`](http://daniel.fone.net.nz/blog/2013/05/20/a-better-way-to-manage-the-rails-secret-token/) (we do now)

## Check!
* [Brakeman](http://brakemanscanner.org/) security scanner for Rails source code
