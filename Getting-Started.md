## Installing the MetaMask Plugin Beta

To get started, you'll need to clone and build our special fork of MetaMask:

```bash
git clone git@github.com:MetaMask/metamask-plugin-beta.git
cd metamask-plugin-beta
yarn install
npm start
```

`npm start` will auto rebuild MetaMask on any file change. You can then [add your custom build to Chrome](https://metamask.zendesk.com/hc/en-us/articles/360016336611-Revert-Back-to-Earlier-Version-or-Add-Custom-Build-to-Chrome).

Chrome will auto-reload the extension when it detects a change, but this auto-reload is not perfectly reliable, so you may want to make a habit of navigating to `chrome://extensions` and clicking the reload icon next to your custom MetaMask:

![reload webextension](https://i.imgur.com/PAZW27F.png)

## Running Plugin Dapps

A plugin has a few parts:

- A normal web front-end
- A `package.json` that defines the plugin and its permissions.
- A number of bundled files pointed at by the `package.json`.

To help you build those bundled files, we have a utility we call [mm-plugin](https://github.com/MetaMask/mm-plugin).

We recommend you clone that repository, and install it globally with `npm` to start:

```bash
git clone https://github.com/MetaMask/mm-plugin
cd mm-plugin
npm i -g mm-plugin
```

This gives you some tools you can use right away. You can read them by running `mm-plugin --help`.

To try out your new plugin branch right away, let's try out an example. You can find several interesting examples in [the examples folder](https://github.com/MetaMask/mm-plugin/tree/master/examples). We'll start with the simplest example, `ping-pong`.

```bash
cd examples/ping-pong
mm-plugin serve
```

This should give you a message `Server listening on: http://localhost:8082`. That port, and the build target are configured in the `.mm-config.json` file, or command line arguments. You can now visit that address in your browser, and if you have installed your plugin branch of MetaMask correctly, you should be able to:

1. Click the `connect` button on the site.
2. Approve the permissions request (which includes the plugin installation!)
3. Click the "Ping" button to receive a "Pong" from the plugin.

If you look closely at the `index.html` file, you'll see that sending this ping required two basic API calls:

- [Request to connect to or install the plugin](https://github.com/MetaMask/metamask-plugin-beta/wiki/Sequence-Diagrams#connecting-to--installing-a-plugin)
- [Calling the ping method on the plugin](https://github.com/MetaMask/metamask-plugin-beta/wiki/Sequence-Diagrams#calling-a-plugin-method)

And if you look in the `index.js` file, you can see just how easy it is to add API methods to connected websites from within a plugin.

You can edit the `index.js` freely, and just run `mm-plugin` again to rebuild the bundle. MetaMask doesn't yet auto-detect updates to the plugin, so you'll have to click "Delete All Plugins" in MetaMask before trying to install again.

For starting your own plugin, you might want to just copy one of the examples to start!