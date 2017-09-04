It connects the component to a Redux store via the [react-redux](https://github.com/reactjs/react-redux) library.
The [top-level component](https://github.com/lsiden/react-component-multi-lingual-form-demo/blob/master/src/index.jsx)
encapsulates this connection in a way that isolates it from any app that uses this component.

The component can do this because it will not share any state with the app that uses it.
It's only interface to its context is through its properties.
