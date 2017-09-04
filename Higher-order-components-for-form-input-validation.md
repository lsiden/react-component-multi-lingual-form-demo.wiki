Higher-order components (HOC) are explained [here](https://facebook.github.io/react/docs/higher-order-components.html).
A method, 
[withValidation()](https://github.com/lsiden/react-component-multi-lingual-form-demo/blob/master/src/lib/with-validation.jsx),
returns a higher-order component that embeds a form-input
and automates validation and display of error message.
A property supplies a custom validation function to each instance that produces an error message
or an empty string if no error is found.
Each validation function is responsible for applying any needed translations to its return value.
