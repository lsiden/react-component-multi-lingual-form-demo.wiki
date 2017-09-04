Higher-order components (HOC) are explained [here](https://facebook.github.io/react/docs/higher-order-components.html).
A method, *withValidation()*,
returns a higher-order component that embeds a form-input
and automates validation and display of error message.
A property supplies a custom validation function to each instance that produces an error message
or an empty string if no error is found.
Each validation function is responsible for applying any needed translations to its return value.
