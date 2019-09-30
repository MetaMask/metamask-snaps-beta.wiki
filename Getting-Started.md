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

For a quick start on the structure of a plugin you might install, head over to our [plugin starter repo](https://github.com/MetaMask/plugin-starter), and maybe look at its [examples](https://github.com/MetaMask/plugin-starter/tree/master/examples).

We don't currently have any APIs for customizing the wallet's appearance, but since your plugin can respond to messages from any domain however it likes, you may simply choose a subdomain to host your plugin's interface at, and have your plugin fully trust (provide extra APIs to) that domain. This can give you a wallet-like experience of a trusted UI that is distinct from the many websites that plugin might otherwise be used to interact with.