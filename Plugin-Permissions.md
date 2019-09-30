* Soon(*TM*) initially requested permissions **must** be specified in the plugin manifest (`web3Wallet.initialPermissions`)
  * It is the plugin developer's responsibility to populate this object and format it per [the `IRequestedPermissions` interface](https://github.com/MetaMask/json-rpc-capabilities-middleware#requestpermissions-irequestedpermissions)
* More permissions can be requested dynamically
* See the [`mm-plugin` repository](https://github.com/MetaMask/mm-plugin) for further details