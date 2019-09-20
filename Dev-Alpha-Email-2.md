# MetaMask Plugin System Developer Alpha

Thank you so much for showing your interest in the plugin system we've been designing here at MetaMask, and thank you especially for your patience while we refine what is likely to be the biggest change we've ever made to our platform.

I know some of us had talked about you building plugins before Devcon, and I know that's a stretch at this point, but at the very least you should be able to take a shot.

In my last email, I introduced our [Web3 Wallet Permissions](https://ethereum-magicians.org/t/web3-login-permissions/3583) framework, and explained this general API would be used from within plugins to request access to basically every meaningful MetaMask API.

We now have [a private repository](https://github.com/MetaMask/metamask-plugin-beta) that I'd like to invite you to, and you can begin your first experiments with this branch of MetaMask. (Please reply with your Github name!)

## An Introduction to Our Goals

### A Bottleneck of Innovation

As the oldest Dapp-login system, the MetaMask team has been through several cycles of innovation on various levels of the Ethereum platform, and have basically felt like we (and any single team) can't really keep up.

- New Tokens
- New Token Standards
- New Networks
- New L2 Scaling Strategies
- New Contract Account Types
- New Name Systems
- New Security Enhancement Strategies
- New kinds of cryptography, for both scaling and privacy

We have tended to get lots of requests for direct integrations, and ultimately we have often been put in a position where either we are choosing a winner (like the ERC-20 standard), at the cost of improved innovation (like the ERC-777 token standard), or we are merely frustrating everyone equally.

Early on we tried to keep our scope as small as possible, by avoiding "choosing winners", not even showing tokens in the wallet for quite a while, if you remember, but eventually we caved to what the users wanted, and they wanted to see more of their account at a glance in their wallet.

Networks would ask us to get in our network list, which we are forced to either expand indefinitely or curate carefully, putting us [in an uncomfortable political position](https://medium.com/metamask/metamasks-vision-for-multiple-network-support-4ffbee9ec64d).

New tokens would ask to be added to [our token-detection registry](https://github.com/MetaMask/eth-contract-metadata), putting an audit burden on our team that is dangerous and uncompensated, and so we suggested [EIP 747](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-747.md) as a way to let users to delegate some of the wallet's functionality to the sites they trust.

This was nice, but it was too small. Dapp developers don't want to list just one token, they want to define new kinds of tokens, on new kinds of networks, that are stored in new ways, with new cryptography. Ethereum attracts developers who see the power of a turing-complete platform, and that's what they deserve.

The plugin system was conceived as an answer to the question: What is the simplest extensible wallet architecture? One that ends the need to develop a new wallet for every new network, or contract account, or asset type that comes along?

---
This was an early sketch, drawn the summer of 2018, showing how an "add network API" could turn MetaMask into an extensible system. The concept of "Network" here has since evolved into what we are calling a "plugin".

![Early add network diagram](https://i.imgur.com/5bjdoVp.png)

## The Alpha API

We have [a fork of MetaMask](https://github.com/MetaMask/metamask-plugin-beta/) that allows you to add a script at runtime which receives almost no authority except for the global [`fetch` API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API), and [the global `crypto` API](https://developer.mozilla.org/en-US/docs/Web/API/Window/crypto), and a new special global `wallet` API which is a superset of [the Ethereum provider](https://metamask.github.io/metamask-docs/API_Reference/Ethereum_Provider), with some special methods for the purposes of this alpha.

These special methods include:
- `.onMetaMaskEvent(eventName, callback)` - Just for beta purposes, exposes every event interal to the MetaMask controllers for Transactions, Networks, and Block tracking. You can trace how these are added [here](https://github.com/MetaMask/metamask-plugin-beta/blob/develop/app/scripts/controllers/plugins.js#L128-L134), we should document these soon.
- `.registerRpcMessageHandler(rpcMessageHandler)` - Discussed below.
- `.getAppKey()` - Discussed below.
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

### Getting Started

For a quick start on the structure of a plugin you might install, head over to our [plugin starter repo](https://github.com/MetaMask/plugin-starter), and maybe look at its [examples](https://github.com/MetaMask/plugin-starter/tree/master/examples).

To make the `ethereum` API less constricting, [we are exposing nearly every API that MetaMask's UI uses internally](https://github.com/MetaMask/metamask-plugin-beta/blob/f22749a10a4d1433402ea20e8dd31004b4540fc0/app/scripts/controllers/permissions.js#L8-L62) behind a [`metamask_` prefix](https://github.com/MetaMask/metamask-plugin-beta/blob/f22749a10a4d1433402ea20e8dd31004b4540fc0/app/scripts/controllers/permissions.js#L231), and making it available via the [permissions system](https://ethereum-magicians.org/t/web3-login-permissions/3583). If that doesn't make sense to you, hold tight, we are composing docs on that as well.

We are also going to expose some basic methods you might want to use, like `confirm` and `alert` for hacking together basic user confirmations, but ultimately for quickly experimenting, you will want to get comfortable adding your own restricted methods (just search `restrictedMethods` on the [`permissions.js` controller](https://github.com/MetaMask/metamask-plugin-beta/blob/develop/app/scripts/controllers/permissions.js#L296-L311)), or for even quicker hacking, you can just pass fully unprotected objects and functions to the plugin context [here](https://github.com/MetaMask/metamask-plugin-beta/blob/c11b4f16783beca36cca9ec802ecfdf90509e44e/app/scripts/controllers/plugins.js#L183-L184). (As you can see, we're exposing `console` directly for debugging purposes)

The `metamask_getState` function will give you a full state object that the MetaMask UI uses to render everything. This is an absolutely private API that will not be available in production, but is designed to get you started quickly, while we are still designing the API surface that we should expose.

At this stage of the plugin system, we have not yet built many APIs specific to any particular plugin's use case. This stage of the beta is designed for developers who are interested in helping define APIs that they would like plugins to have.

### App Keys

The one special API we have shipped for this plugin alpha is an experimental early-version of [EIP 1775](https://ethereum-magicians.org/t/eip-erc-app-keys-application-specific-wallet-accounts/2742). The API for now is very simple: Every plugin can request a unique secret seed based on `hash(script_origin + user_private_key)`. It is available on the plugin global as `wallet.getAppKey()`. This method returns a promise, which resolves to a 32 byte (64 character) hex-encoded string which will be re-generated if the user were to have their computer wiped but restored MetaMask from the same seed phrase. Later on we will probably allow requesting a unique app key per exposed user account, for the sake of coherent persona management.

This was a required feature for multiple layer-2  teams, especially ones dealing with unsupported cryptography.

## The Types of APIs We Hope to Add

In particular, we are interested in general-purpose permissions that can enable the most use cases with the most obviously safe implementations, and always with a very human-readable description, because that description is how the permission will be represented to an end-user.

Some example plugin-centric APIs that we are likely to be interested in:

- The ability to mark a displayed address as safe or dangerous, with a warning or endorsement. (For security plugins)
- The ability to display additional assets in the token list, with the ability to render a custom view when selecting that asset. (For new token standards, layer 2 networks, and potentially other networks entirely)
- The ability to provide an additional account and handle transactions for that account. (For contract account support)
- The ability to interpret a name as a particular address or resource type. (for alternative name system plugins)

Also, still coming is the ability for a plugin to provide its own API to sites that the user visits.

One of the primary uses of this beta program is for you to figure out what the most important permissions you would need to make a wallet work with your use cases. We're going to be looking for the highest-impact APIs to expose, and we expect managing those, integrating them into our design, and reviewing them for security to become an important part of our work.

## Modifying MetaMask

If that all sounds good to you, you are probably also going to need to get your hands a little dirty, and learn how to modify MetaMask itself. If you're very confident reading our code, maybe you'll jump in, but if you'd like some video tours, here's what we have now:

- [An old but thorough video  to MetaMask development](https://consensys.zoom.us/recording/play/0TADTTVWZNvCqBxTrVdQSviHJsOLToUIacftoqJHd6ldIGzKZPiSNE-tRZREWjuH?continueMode=true).
- [An more recent video exploration of our current UI architecture](https://consensys.zoom.us/recording/play/QqfOV33gWTmJ2yViVj7g1XCYUGBIPXQUZjM3F9G8YCwCpztnRgQgj_Kqp9s34h7A?autoplay=true&startTime=1549928082000)

Those videos are a it old, so we'll hope to make some newer videos on editing Metamask itself soon.

## SES Concerns

Like I mentioned last time, we are using [Secure Ecmascript](https://github.com/Agoric/SES) to sandbox plugins, and limit their access to global scope and prototypes.

When building with [the `plugin-starter` script](https://github.com/MetaMask/plugin-starter), you will occasionally hit errors related to loading your scripts into the SES environment. This is usually caused by one of your dependencies trying to access a global API, or overwriting the prototype of a "primordial" like `String` or `Object`, or doing something else clever with the JavaScript environment. Sometimes the only way to fix these issues is to submit changes to those dependencies. Other times you may need to open issues on the SES repo itself.

The good news is that generally these fixes encourage better development practices all around, and increase security of your dependencies, so consider this a moment to ensure your plugin code has the highest possible hygiene.

## Conclusion

I know, that was a lot! It's very rough and early, but hopefully that's what you signed up for. We are inviting you during this rough phase so we can refine the whole system and improve it, and hopefully you can help us define permissionless innovation at the wallet layer.

We'll hopefully have a few improvements and updates to share soon, feel free to ask questions on the relevant repositories, and we'll do our best to keep up with you!

That said, next week (September 23-27) is our MetaMask team retreat! Forgive us for being less-available during this time, we're going to do our best to regularly respond to any questions or issues on the plugin repos regardless. We're probably going to have an internal plugin hackathon, too.

Enjoy, have fun, and please let us know what changes would make the biggest difference to you!

I'm using this message to kick-off [a Wiki on the plugin-beta repository](https://github.com/MetaMask/metamask-plugin-beta/wiki/MetaMask-Plugin-Beta), please feel free to enhance the documentation there for your other teammates and beta participants!
