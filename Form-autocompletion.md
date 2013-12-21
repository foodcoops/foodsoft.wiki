Most, if not all, browsers offer to a) provide autocompletion for form fields based on previous inputs, and b) offer to remember username and password. This can be very convenient. This can be very annoying when it happens at the wrong places (like filling in your password in an edit form for another user).

Currently (end 2013), both autocompletion and password remembering is controlled with the autocompletion option. Browser support has subtle differences. [See](http://stackoverflow.com/questions/2530/how-do-you-disable-browser-autocomplete-on-web-form-field-input-tag) [these](http://stackoverflow.com/questions/582244/is-there-a-w3c-valid-way-to-disable-autocomplete-in-a-html-form) [answers](http://stackoverflow.com/questions/17719174/autocomplete-off-is-not-working-when-the-input-type-is-password-and-make-the) and [hacks](http://verysimple.com/2007/03/07/forcing-firefox-to-obey-autocompleteoff-for-password-fields/), as well as [Mozilla](https://developer.mozilla.org/en-US/docs/Mozilla/How_to_Turn_Off_Form_Autocompletion) and [Microsoft](http://msdn.microsoft.com/en-us/library/ms533032%28VS.85%29.aspx) notes.

## Desired behaviour

* Create user
  - browser doesn't fill in username&password
  - browser doesn't autocomplete password when entering a recognised username
  - browser doesn't save username&password on edit form
  - browser may autocomplete other fields like surname
* Login
  - browser doesn't offer username&password from create user form
  - browser offers to remember password on login
* Login again (after logout)
  - browser offers to autocomplete username&password
* User profile
  - browser doesn't fill in username&password (or confirmation fails when not changing password)
  - browser doesn't fill in in password when entering a recognised username
  - browser may save username&password when entered
* Signup (with plugin)
  - browser offers to remember username&password on signup

## Notes for forms

* Make sure to put the username field just before the password field.
  * For foodsoft's [`user_form_fields`](https://github.com/foodcoops/foodsoft/blob/master/app/views/shared/_user_form_fields.html.haml), this means  `email`, then `nick` (when `use_nick` is not false), then `password` and `password_confirmation`.
* When not desiring autocomplete, better use `autocomplete=off` on both the form and the desired fields.
  * Some report that if you do want autocompletion on some fields anyway, you can add `autocomplete=on` to these.
* Even with autocompletion set to off, the browser may still decide to store username and password, depending on fields names. And even autocomplete username and password :/ (see Mozilla docs for some info).

## Browsers to test
* Firefox
* Chromium
* Safari
* IE
