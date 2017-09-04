The project that this demo is derived from may be used by anyone anywhere in the world.
To promote its usability, I want to make it available in as many languages as possible
that will cover a good chunk of the connected world.

I searched for available translation libraries,
but found that they seemed to support only server-side translations,
or they contained many features that were not needed by this app,
such as pluralization.
I wanted something simple so I rolled my own tiny
[translator component](https://github.com/lsiden/react-component-multi-lingual-form-demo/blob/master/src/lib/translator.js).
I will not publish this as a separate component because it is too trivial.

Actual translations are provided in the
[languages](https://github.com/lsiden/react-component-multi-lingual-form-demo/tree/master/src/lib/languages) directory.

The component integrates it in such a way that its use is optional.
The component will work without any languages provided.
