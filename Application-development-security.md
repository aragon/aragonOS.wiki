**Security considerations:**

* Add the `onlyDAO` modifier to all critical write functions. This ensures a function can only be called if the DAO Permissions Oracle (aka Bylaws) allows it.
* `dao_msg` values before the app does an external call. After that, it can be modified as result of the other call.
* As a security measure use `external` functions as much as possible. `onlyDAO` + `external` ensures the call has gone through the DAO and has explicit permissions to be called. Otherwise other members of the contract can call a function that should have more protection