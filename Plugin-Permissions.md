* If your plugin needs to have any permissions by default on install, they **must** be specified in the plugin manifest as: `web3Wallet.initialPermissions`
  * It is the plugin developer's responsibility to populate this object and format it per [the `IRequestedPermissions` interface](https://github.com/MetaMask/json-rpc-capabilities-middleware#requestpermissions-irequestedpermissions).
* The plugin can request further permissions dynamically after install.
* See the [`mm-plugin` repository](https://github.com/MetaMask/mm-plugin) for further details.