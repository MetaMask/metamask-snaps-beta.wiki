We have [a fork of MetaMask](https://github.com/MetaMask/metamask-plugin-beta/) that allows you to add a script at runtime which receives almost no authority except for:

- [the global `fetch` API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
- [the global `crypto` API](https://developer.mozilla.org/en-US/docs/Web/API/Window/crypto)
- [the global `SubtleCrypto` API](https://developer.mozilla.org/en-US/docs/Web/API/SubtleCrypto)
- A new special global `wallet` API which is a superset of [the Ethereum provider](https://metamask.github.io/metamask-docs/API_Reference/Ethereum_Provider), with some special methods for the purposes of this alpha.

Other exceptions can be viewed within [the MetaMask plugin controller](https://github.com/MetaMask/metamask-plugin-beta/blob/4f11f1dae5aa3970500e0adae2baee8b809554f2/app/scripts/controllers/plugins.js#L225-L237).

These APIs (especially `fetch`) are provided for convenience purposes, and may be subject to replacement with a restricted method in the future, ensuring user consent, and reducing user tracking.

## The Plugin `wallet` API

The `wallet` API has all the normal APIs that the Ethereum provider has, but also:
- `.onMetaMaskEvent(eventName, callback)` - Just for beta purposes, exposes every event interal to the MetaMask controllers for Transactions, Networks, and Block tracking. You can trace how these are added [here](https://github.com/MetaMask/metamask-plugin-beta/blob/develop/app/scripts/controllers/plugins.js#L128-L134), we should document these soon.
- `.onUnlock(callback)` to get notified when the wallet is unlocked. Useful when calling app keys (below).
- `.registerRpcMessageHandler(rpcMessageHandler)` - Discussed below.
- `.getAppKey()` - Discussed [below](https://github.com/MetaMask/metamask-plugin-beta/wiki/Plugin-API#app-keys).
- `.updatePluginState(yourStateToPersist)` - Used to persist state to our store.
- `.getPluginState()` - Returns whatever the most recent value you passed to `.updatePluginState()`. Useful when first starting up your plugin to restore its state.

Additionally, there are more [RPC restricted methods](https://ethereum-magicians.org/t/web3-login-permissions/3583) available that you can request, too many to list here, but you can view the full list [here](https://github.com/MetaMask/metamask-plugin-beta/blob/develop/app/scripts/controllers/permissions/restrictedMethods.js). They lack great API documentation, but if you really need one, we can help you figure it out.

These APIs are not set in stone at all, and are instead meant to be a minimum viable platform for us all to experiment with what it means to make a wallet extensible at runtime.

On the current draft of this branch, adding a plugin is itself a [restricted method](https://ethereum-magicians.org/t/web3-login-permissions/3583), and so getting permission to add a script and adding it is a two-call process. (We will almost certainly tighten this flow up a bit, but we wanted to get it out to you as quckly as possible.) You can see [a few example plugins and compatible dapps on the plugin-starter repository](https://github.com/MetaMask/plugin-starter/tree/master/examples).

Let's say you were hosting a plugin `example1.json` file on `http://localhost:8080` (eventually we hope to support loading from an ethereum name or ENS address, but we're supporting http first for the beta and local development purposes!). **There are currently two ways to install a plugin**, one eager and one lazy.

### Lazy Loading a Plugin

The lazy-loading method is a little simpler to use, and frames the plugin as a message recipient, and only installs the plugin the first time you send a message to it:

```javascript
// Assume an async function so I can use await:
async () => {

// In development your plugin URL is probably just on localhost:
const pluginUrl = 'http://localhost:8080'
const pluginNamespace = `wallet_plugin_${pluginUrl}`

// First request permission to send messages to the plugin:
await ethereum.send({
  method: 'wallet_requestPermissions',
  params:[{
    [pluginNamespace]: {},
  }],
})

// Once that namespace has been permitted, you can send requests to it!
const response = await ethereum.send({
  method: pluginNamespace,
  params: [whateverYourPluginAccepts],
})

console.log(response.result)

}()
```

The plugin itself is able to handle those requests like this:

```javascript
wallet.registerRpcMessageHandler(async (originString, requestObject) => {
  // The plugin can now respond to the requesting origin in any way it likes!
  // You might switch on originString to enforce permissions,
  // You might switch on requestObject.method to adjust behavior!

  return 'Success!'
})
```

## Additional Methods

To make the `ethereum` API less constricting, [we are exposing nearly every API that MetaMask's UI uses internally](https://github.com/MetaMask/metamask-plugin-beta/blob/f22749a10a4d1433402ea20e8dd31004b4540fc0/app/scripts/controllers/permissions.js#L8-L62) behind a [`metamask_` prefix](https://github.com/MetaMask/metamask-plugin-beta/blob/f22749a10a4d1433402ea20e8dd31004b4540fc0/app/scripts/controllers/permissions.js#L231), and making it available via the [permissions system](https://ethereum-magicians.org/t/web3-login-permissions/3583). If that doesn't make sense to you, hold tight, we are composing docs on that as well.

We are also going to expose some basic methods you might want to use, like `confirm` and `alert` for hacking together basic user confirmations, but ultimately for quickly experimenting, you will want to get comfortable adding your own restricted methods (just search `restrictedMethods` on the [`permissions.js` controller](https://github.com/MetaMask/metamask-plugin-beta/blob/develop/app/scripts/controllers/permissions.js#L296-L311)), or for even quicker hacking, you can just pass fully unprotected objects and functions to the plugin context [here](https://github.com/MetaMask/metamask-plugin-beta/blob/c11b4f16783beca36cca9ec802ecfdf90509e44e/app/scripts/controllers/plugins.js#L183-L184). (As you can see, we're exposing `console` directly for debugging purposes)

The `metamask_getState` function will give you a full state object that the MetaMask UI uses to render everything. This is an absolutely private API that will not be available in production, but is designed to get you started quickly, while we are still designing the API surface that we should expose.

At this stage of the plugin system, we have not yet built many APIs specific to any particular plugin's use case. This stage of the beta is designed for developers who are interested in helping define APIs that they would like plugins to have.

### App Keys

The one special API we have shipped for this plugin alpha is an experimental early-version of [EIP 1775](https://ethereum-magicians.org/t/eip-erc-app-keys-application-specific-wallet-accounts/2742). The API for now is very simple: Every plugin can request a unique secret seed based on `hash(script_origin + user_private_key)`. It is available on the plugin global as `wallet.getAppKey()`. This method returns a promise, which resolves to a 32 byte (64 character) hex-encoded string which will be re-generated if the user were to have their computer wiped but restored MetaMask from the same seed phrase. Later on we will probably allow requesting a unique app key per exposed user account, for the sake of coherent persona management.

This was a required feature for multiple layer-2  teams, especially ones dealing with unsupported cryptography.