## Requesting Permissions

If your plugin needs to have any permissions by default on install, they **must** be specified in the plugin manifest as: `web3Wallet.initialPermissions`

It is the plugin developer's responsibility to populate this object and format it per [the `IRequestedPermissions` interface](https://github.com/MetaMask/json-rpc-capabilities-middleware#requestpermissions-irequestedpermissions).

The plugin can request further permissions dynamically after install using [EIP 2255 wallet permissions](https://ethereum-magicians.org/t/web3-login-permissions/3583).

See the examples in the [`snaps-cli` repository](https://github.com/MetaMask/snaps-cli) for further details.

## Adding Additional Restricted Methods to MetaMask

To add additional permissions you can request to your custom fork of MetaMask, you will need to add them to the `restrictedMethods` object in [the permissions controller](https://github.com/MetaMask/metamask-plugin-beta/blob/e149a8d9dea1c4ecd13f248227b0b7b298064e5e/app/scripts/controllers/permissions/restrictedMethods.js#L66-L210). These entries follow the format specified by [json-rpc-capabilities-middleware](https://github.com/MetaMask/json-rpc-capabilities-middleware).