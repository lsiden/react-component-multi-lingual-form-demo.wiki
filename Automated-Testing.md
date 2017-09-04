This demo uses Facebook's [Jest](https://facebook.github.io/jest/)
as its test runner and assertion library,
and Airbnb's [Enzyme](https://github.com/airbnb/enzyme) library
to render DOM elements from React components and manipulate them.

I have taken care to write unit-tests that test
component behavior rather than implementation.
The only serious challenge I encountered when writing tests
was how to test that higher-order components returned by *withValidation()*
re-rendered their error messages
when the language property of the main component changed.

All the form inputs receive their *translator*
property from the [Redux](http://redux.js.org/) store.
The top-level component returned by src/index.jsx
connects the main component from src/alc.jsx to a React store by
wrapping in in a <Provide> selector.
However, the component returned by src/alc.jsx depends on other features
such as the actual language dictionaries.

In order to make my tests as independent as possible from implementation,
my test in 
[alc.spec.jsx](https://github.com/lsiden/react-component-multi-lingual-form-demo/blob/master/src/__test__/alc.spec.jsx)
had to wrap the top-level component in react-redux
[Provider](https://github.com/reactjs/react-redux/blob/master/docs/api.md#provider-store)
component.
This required providing a reducer function, and action-creator,
and a component to wrap the top-level non-connected component
in a *<Provider>* selector in order to connect it with the test store.

That was a lot more work than I'd like to see in a test setup,
but I don't yet know of a better way.
If you think you have one, feel free to send me a pull-request.