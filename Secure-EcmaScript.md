## SES Concerns

We are using [Secure Ecmascript](https://github.com/Agoric/SES) by [Agoric](https://agoric.com/) to sandbox plugins and limit their access to global scope and prototypes. It is not yet completely production ready, but it is built on [Realms, which is a standards-track browser API](https://github.com/tc39/proposal-realms).

You can watch a wonderful video exploring the motivations and approach they took [here](https://www.youtube.com/watch?v=w9hHHvhZ_HY&list=PLzDw4TTug5O0ywHrOz4VevVTYr6Kj_KtW&index=8&t=0s).

The underlying Realms shim is already in use in production at both Salesforce and [Figma](https://www.figma.com/blog/how-we-built-the-figma-plugin-system/), building confidence in its approach.

When building with [the `plugin-starter` script](https://github.com/MetaMask/plugin-starter), you will occasionally hit errors related to loading your scripts into the SES environment. This is usually caused by one of your dependencies trying to access a global API, or overwriting the prototype of a "primordial" like `String` or `Object`, or doing something else clever with the JavaScript environment. Sometimes the only way to fix these issues is to submit changes to those dependencies. Other times you may need to open issues on the SES repo itself.

The good news is that generally these fixes encourage better development practices all around, and increase security of your dependencies, so consider this a moment to ensure your plugin code has the highest possible hygiene.