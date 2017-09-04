The HOC returned by *withValidation()* does not display any text of its own.
[separation of concerns](https://www.wikiwand.com/en/Separation_of_concerns)
suggests that the HOC returned by *withValidation()*
not have to know about the current language or whether it has changed.
The validation method supplied as a property is responsible for any needed translation.
Therefore, it does not know when the language changes.

Getting the page to re-display an error message in a new language
when the language changes was a challenge.
I was able to accomplish this by means of
[componentWillReceiveProps() and forceUpdate()](https://facebook.github.io/react/docs/react-component.html)
in the top-level component returned by
[src/alc.jsx](https://github.com/lsiden/react-component-multi-lingual-form-demo/blob/master/src/alc.jsx).

This may not be a typical use-case.
Normally, we would like to set the language based on the HTTP
[Accept-Language header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Accept-Language).
However, [a post on the w3.org site](https://www.w3.org/International/questions/qa-accept-lang-locales)
suggest that this may not be sufficient for all end users,
and recommends that apps provide a way for the end user to override this setting.
Even so, we would expect an end user to override this once
when they first see the page,
and then not feel a need to do so again.

Regardless,
once this override is available,
there is nothing to stop an end user from manipulating it
even after they have begun using the app.
This might happen when the form displays an error message
and the end user realizes that he/she does not understand it in the chosen language
while another language is available that he/she understands.
Therefore, I deemed it worth the effort to
make sure that error messages change appropriately
whenever the user selects a new language.
