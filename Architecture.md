aragon-core has a somewhat unusual architecture given that its main design goal is for it to be extensively customizable and extensible.

There are four main components in every DAO:

![Basic architecture](https://github.com/aragon/aragon-core/raw/master/rsc/basic-arch.png)

### DAO

The entrypoint for all Aragon DAOs is [`DAO.sol`](https://github.com/aragon/aragon-core/blob/master/contracts/dao/DAO.sol). The DAO contract is a very simple one that just does a `delegatecall` on all functions to another contract called the `Kernel`.

The idea for this contract is to be the only part of the system that never changes. It is possible to completely upgrade any other part of the system but the DAO identity and its storage will be constant. 

This means token holdings by the DAO or any other interaction with other contracts is possible without any kind of migration.

### Kernel 

The Kernel is where the main logic for the DAO lives. It is responsible for dispatching functions to specific business logic. 

Thanks to being `delegatecall`ed from the DAO, it allows the Kernel to completely act on the DAO's behalf. Basically code running on the Kernel is 'dynamically added' to DAO code.

The kernel can write to the DAO Storage and modify any aspect of it, including changing the Kernel.

When a call hits the kernel (in any way the kernel can be called), it is responsible to check whether the action can be performed (by asking to an oracle) and see where the logic regarding that call is hosted (if not in the Kernel itself).

The kernel will `delegatecall` if the call is directed to an Organ (think of a Kernel extension) or will it `call` to a sandboxed Application.

### Organs

Organs are extensions to the Kernel logic and can be installed without modifying the Kernel. Logic in organs should be as little as possible and very secure and tested as it can modify everything the kernel can.

### Applications

Applications are where as much interesting business logic as possible lives. It is where Aragon orgs should be extended.