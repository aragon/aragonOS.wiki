The kernel is responsible for receiving the transaction in the different accepted forms, check whether the action is allowed to be performed and gets and dispatches the transaction to the correct component.

Before going into detail on how the different parts work, this graph is an overview of the flow of a transaction in the kernel:

![kernel architecture flow](https://github.com/aragon/aragon-core/blob/master/rsc/kernel-arch.png?raw=true)

## Transaction entrypoints
### Vanilla Ether transaction



