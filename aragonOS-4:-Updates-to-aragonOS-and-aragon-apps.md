# Updates to aragonOS and aragon-apps

## **NOTE**: A [migration guide](https://hack.aragon.org/docs/aragonos-4-migration) and [updated documentation](https://hack.aragon.org/docs/aragonos-ref) are available on [hack.aragon.org](https://hack.aragon.org)

- Since:  01-04-2018 (`@aragon/os@3.1.3`)
- To:     25-10-2018 (`@aragon/os@4.0.0`)

Numerous improvements to both the underlying framework, [`aragonOS`](https://github.com/aragon/aragonOS),
as well as the "first-party" applications built on top of it, [`aragon-apps`](https://github.com/aragon/aragon-apps/),
have been completed over summer 2018.

At a future point in time, the information provided in this document will be
available to developers under our [documentation website](https://hack.aragon.org).

Auditing checkpoints:

- aragonOS: [audit-review-freeze](https://github.com/aragon/aragonOS/tree/audit-review-freeze) tag ([`05ee60d2`](https://github.com/aragon/aragonOS/tree/05ee60d20bf01e16b2012cf9e95a606a21b9a127))

- aragon-apps: [audit-review-freeze](https://github.com/aragon/aragon-apps/tree/audit-review-freeze) tag ([`cb199980`](https://github.com/aragon/aragon-apps/tree/cb199980467c83e7645733c1c27036f9d7344f7b))

## `aragonOS 4`

Efforts around `aragonOS 4` have focused on new concepts and interfaces
that aim to make it easier for application developers to create and deploy safe
contracts.

These introductions fall under two main categories:

- Contract lifecycle guarantees; and
- Application capabilities

**Lifecycle guarantees** govern the stages of "life" a deployed contract may fall
under, as well as their expected functionality at any given stage. Primarily,
these guarantees should help avoid confusion over whether a certain contract
can be used directly, or only as a base logic contract behind another proxy
contract.

**Application capabilities** are feature extensions available through `AragonApp`
that may extend functionality in a given way. These include:

- ETH and token recoverability (**new**; enabled by default)
- Natively depositable proxies for ETH (**new**; disabled by default)
- EVMScript (included by default)
- Forwarding interface (not included by default)

### Lifecycle Guarantees

Lifecycle guarantees were partly available in `aragonOS 3` through the
`Initializable` contract, which was included with `AragonApp`.

`aragonOS 4` introduces `Petrifiable`, as well as `AutoPetrified`, (see
[changeset](https://github.com/aragon/aragonOS/pull/355/files)) to ensure that
deployed base contracts are never utilizable. `Petrifiable` is built as an
extension to `Initializable`, with the behaviour that contracts who are
"petrified" can be assumed to be never initialized. `AutoPetrified` petrifies a
contract on deployment, through the constructor.

The main use case for `Petrifiable` is to mark base contracts as unusable, to
allow developers to control whether they want their application contracts to be
usable directly through the deployed contract or only via a proxy contract.

By default, `AragonApp` now inherits from `AutoPetrified`, so all application
contracts building from `AragonApp` will be petrified by default. It is
important to note that making sure this is the case is still the responsibility
of the application developer, as he has to protect any publicly-accessible
functionality from being accessible in a petrified state himself.

Some additional `hasInitialized()` checks are included in `AragonApp` and
`Kernel` to make this responsibility less bothersome (e.g. including it in the
`auth` modifier and `canPerform()`).

The contract lifecycle of an `AragonApp` now looks like this:

```
Not deployed ---> Base deployed (immediately petrified and assumed unusable)
                       |
                       |---> Proxy deployed ---> Proxy initialized (now usable)
```

With `Petrifiable`, applications now **must** be initialized before they can be
used, even if they had no use for initialization before.

Any attempt at initializing or using `AragonApp` base contracts should fail if the
application developer has successfully secured their contract. By making base contracts
unusable we can provide additional assurance that they will always be available and they
cannot be self-destructed.

Additionally, `aragonOS` provides a "backdoor" to `AragonApp` through
`UnsafeAragonApp`, which disables this default protection to allow application
developers to create contracts which can be directly used without a proxy.

In the case of `UnsafeAragonApp`, the lifecycle looks like:

```
Not deployed ---> Base deployed --> Base initialized (now usable)
                       |
                       |---> Proxy deployed ---> Proxy initialized (now usable)
```

### Application Capabilities

Only the depositable proxies and escape hatch recoverability are new since
01-04-2018.

#### Depositable Proxies

`@aragon/os@3.1.5` introduced the concept of depositable proxies (see [original
changeset](https://github.com/aragon/aragonOS/pull/281/files) and [additional
changeset to disable it by default](https://github.com/aragon/aragonOS/pull/401)).

Depositable proxies were designed to enhance application proxies to allow them
to receive ETH on native, gas-limited, `.send()`s and `.transfer()`s due to the
gas calculations of `DelegateProxy`s. This functionality relied on the gas
limit for a call.

Afterwards, in `@aragon/os@4.0.0-beta.1`, we added the ability to enable and
disable ETH depositability inside apps, and disable it by default so that most
application contracts would not behave differently based on the amount of gas
sent to a call.

Right now, both `AragonApp`s and `Kernel`s should not able to receive ETH
whether in their base contracts, or in a proxy. Most tokens, of course, we
can't control.

#### Escape Hatch for ETH and Tokens

`@aragon/os@3.1.5` also introduced the concept of ETH and token recoverability
(see [changeset](https://github.com/aragon/aragonOS/pull/281/files)).

The `transferToVault()` escape hatch included in `AragonApp`s and `Kernel`s is
intended for users to be able to recover any mistakenly sent ETH or tokens to a
defined "default" vault for the organization. Note that, again, `AragonApp`s
and `Kernel`s (and their proxies) are not able to receive ETH by default.

An `allowRecoverability()` hook is included for application contracts to define
their own behaviour regarding recoverability.

This capability can be nuanced for application contracts that are meant to hold
or receive ETH or tokens. For example, the `Token Manager` is meant to hold and
control minted organization tokens, and so should prevent recoverability for
those tokens. Another example is the `Vault`, which should prevent
recoverability altogether when initialized. A further point of complexity is
changing an app's default recoverability capabilities based on its
lifecycle–`Finance` is recoverable only when not initialized, to avoid ETH or
tokens being locked in an ususable contract.

#### Misc.

Apps **must** be connected to a `Kernel` instance for them to be usable, if they use the authorization checks properly (part of [changeset for `Petrifiable`](https://github.com/aragon/aragonOS/commit/1e4ce6cc26b293daf7f4187b4560c27082d2ddcc)).

Apps instantiated through `Kernel.newAppInstance()` or
`Kernel.newPinnedAppInstance()` can now be directly initialized by providing the calldata for
the initialization call, which is executed right after the proxy is created
([changeset](https://github.com/aragon/aragonOS/pull/415/files)).

The `Kernel` now uses an explicit two-level mapping for app namespacing rather
than using a hash of concatenated bytes ([changeset](https://github.com/aragon/aragonOS/pull/410/files)).

All contracts have been upgraded to `solc@0.4.24` ([changeset](https://github.com/aragon/aragonOS/pull/383/files)).

Proxies are now implemented via unstructured storage ([changeset](https://github.com/aragon/aragonOS/pull/376/files)).
This additional abstraction allows application contracts inheriting from
`AragonApp` to start at slot 0, simplifying their storage model, as well as
making it easier to upgrade in the future.

`DelegateScript` and `DeployDelegateScript` were removed, as they weren't being
used and we could not find a satisfiable method of making them safe
([changeset](https://github.com/aragon/aragonOS/pull/324/files)).

### Raw List of Changes

Important changes are highlighted in **bold**. Breaking changes from `aragonOS 3` are noted with `[Breaking]`.

Lists raw contract changes.

- [`cdaed71`](https://github.com/aragon/aragonOS/commit/cdaed716ef51213e57663629de6319c5542b2d8c) (25-10-2018): Document and fix potentially uninitialized bytes array when force casting `bytes` to and from `uint256[]` 
- [`e3fb067`](https://github.com/aragon/aragonOS/commit/e3fb067ea54729e3ecb93c090adc76adc981e107) (23-10-2018): `[Breaking]` Publicly expose `EVMScriptRunner.getEVMScriptRegistry()`
- [`9406059`](https://github.com/aragon/aragonOS/commit/940605977685cc9ad5ee85d67a6c310e3e8aab24) (23-10-2018): `[Breaking]` Prune unnecessary public constants to optimize gas during deployment
- [`c469d8f`](https://github.com/aragon/aragonOS/commit/c469d8f006cd4ec0c1fe423eeaf82fa081b10693) (22-10-2018): Add clarification comments about how `IsContract` is meant to be used
- **[`a684791`](https://github.com/aragon/aragonOS/commit/a68479107f564e6be98a6b877b78f635fca96dbe) (16-10-2018): Add revert reasons**
- [`683d4f8`](https://github.com/aragon/aragonOS/commit/683d4f836e69d84ec2a20c92d8b240477a2b2295) (08-10-2018): Remove redundant `kernel` check in `AragonApp.getRecoveryVault()`
- [`7d70ffe`](https://github.com/aragon/aragonOS/commit/7d70ffe8280045542f05a0ea82a771f685983247) (08-10-2018): `[Breaking]` Change `EVMScriptRegistry`'s executor storage to a mapping instead of an array
- [`f67fa5d`](https://github.com/aragon/aragonOS/commit/f67fa5d9448c653cbc8f381172c5bed6fe6c4122) (08-10-2018): Use non-strict pragma for `KernelConstants` as it's inherited by `AragonApp`
- [`7a5078a`](https://github.com/aragon/aragonOS/commit/7a5078a3fc854c970ea982f319592ff2ecb4aeaf) (28-09-2018): Add the ability to "burn" permission managers, so as to throw away or freeze a permission permanently
- [`8d2f97d`](https://github.com/aragon/aragonOS/commit/8d2f97ddf7bb3d847acc483c13caad857a3996b0) (28-09-2018): `[Breaking]` Change `Repo`'s storage of versions to a mapping instead of an array
- [`c7f001b`](https://github.com/aragon/aragonOS/commit/c7f001bdc3378415c498759b5248ab61174b470d) (18-09-2018): Fix visibility order for constants
- [`88619af`](https://github.com/aragon/aragonOS/commit/88619aff9799993cd98f2501f42ac2684bc6535f) (05-09-2018): Optimize multiplication in `SafeMath64` and `SafeMath8`
- [`7fca564`](https://github.com/aragon/aragonOS/commit/7fca564a0387a0a99eba5d100469796615367f39) (04-09-2018): Use `TimeHelpers` in `ACL`
- **[`a56234e`](https://github.com/aragon/aragonOS/commit/a56234e3c0265878d5f105c6be2b81f2108f57d6) (04-09-2018): `[Breaking]` Allow depositable functionality to be enabled or disabled, and default to disabled**
- **[`e07c379`](https://github.com/aragon/aragonOS/commit/e07c3798c69f88134b52aeb6c299141ba1c74170) (04-09-2018): `[Breaking]` Allow apps to be initialized when being instantiated from a `Kernel`**
- **[`5b880fc`](https://github.com/aragon/aragonOS/commit/5b880fc35b622056a7651ee51c9e73b58b7391df) (03-09-2018): `[Breaking]` Use explicit mappings in `Kernel` for different namespaces rather than using a hash of concatenated bytes**
- [`94f70e5`](https://github.com/aragon/aragonOS/commit/94f70e52002cdabb6f8c7ea6ab11ef0d470cb70d) (30-08-2018): Use `auth` modifier in `ACL`
- [`d268367`](https://github.com/aragon/aragonOS/commit/d268367c8480377b8a9a0c33f24c0f0c1ce90327) (27-08-2018): `[Breaking]` Remove unused token contracts from libraries
- [`f94d43d`](https://github.com/aragon/aragonOS/commit/f94d43d5a934ec116a2dbdb2bb1be2607c8cee66) (27-08-2018): Add functionality to allow re-enabling executors in `EVMScriptRegistry`
- **[`bfed147`](https://github.com/aragon/aragonOS/commit/bfed147dd906a7ecb39dd36848353986d21134cc) (26-08-2018): `[Breaking]` Upgrade to `solc@0.4.24`**
- [`5bec9d0`](https://github.com/aragon/aragonOS/commit/5bec9d08fab95b3e1a29dfbc5ba77d2a8e7df3fa) (23-08-2018): `[Breaking]` Always check that base contracts are a contract
- **[`1e4ce6c`](https://github.com/aragon/aragonOS/commit/1e4ce6cc26b293daf7f4187b4560c27082d2ddcc) (22-08-2018): `[Breaking]` Add `Petrifiable`**
- [`3e5c75d`](https://github.com/aragon/aragonOS/commit/3e5c75d7e7e317f174a0dfeb4d499874951b7cdd) (22-08-2018): `[Breaking]` Use explicit nonces to calculate hashes in the `ACL`
- [`db0ecb6`](https://github.com/aragon/aragonOS/commit/db0ecb600bfc3eb154b89fcf64e327ec608e1d23) (22-08-2018): `[Breaking]` Remove sender param from `ACL`
- **[`1ee632b`](https://github.com/aragon/aragonOS/commit/1ee632bfe566acba20f578a8af4ff72ec10ed4dc) (22-08-2018): `[Breaking]` Move to unstructured storage**
- [`ae97af2`](https://github.com/aragon/aragonOS/commit/ae97af2c67e356cf19e0b7d9837260cac76fa67d) (22-08-2018): Add type getter to EVMScript executors
- [`5064958`](https://github.com/aragon/aragonOS/commit/50649588334b5f14050b7f58332f45b5f990870a) (22-08-2018): Emit events when enabling or disabling executors in `EVMScriptRegistry`
- [`4b873bb`](https://github.com/aragon/aragonOS/commit/4b873bb641c6497454545026ff87be2ca9b3a622) (15-08-2018): Update `SafeMath` libraries to current gas-optimized versions
- [`796ebfd`](https://github.com/aragon/aragonOS/commit/796ebfd3da3cf4d7de152d0933be80960f08b77b) (15-08-2018): Log when permissions are set with parameters
- [`898310f`](https://github.com/aragon/aragonOS/commit/898310fe724600710a518b5c843ba557b9f5ac42) (10-08-2018): Add `TimeHelpers` and `UintHelpers` to use the same interface for obtaining `uint64` time values
- [`1c2ba2c`](https://github.com/aragon/aragonOS/commit/1c2ba2c85e176922618609646f23c959654a070f) (01-08-2018): Add another helper to `ACLSyntaxSugar`
- [`2392a50`](https://github.com/aragon/aragonOS/commit/2392a50268d06ac1210e7713404f3e22d73b4342) (27-07-2018): Use static types more, rather than raw `addresses`
- [`6466d21`](https://github.com/aragon/aragonOS/commit/6466d21c0624d4dc3e80d4aea0fb3a2d845153ae) (26-07-2018): Add log for EVM script result after execution
- [`540c4ae`](https://github.com/aragon/aragonOS/commit/540c4aea653872cf597cf70035d0abe182c45164) (26-07-2018): Make fallbacks external
- [`623c498`](https://github.com/aragon/aragonOS/commit/623c498045cd12e31f7fcab5806d7bff9b2cd683) (25-07-2018): Remove obsolete `kernelIntegrity` modifier
- [`9e673e7`](https://github.com/aragon/aragonOS/commit/9e673e753fb819bb9ace838f00cb5a876c454423) (13-07-2018): Add `SafeMath8` for math operations on `uint8`s
- [`f3ba361`](https://github.com/aragon/aragonOS/commit/f3ba3619630f9caa38aaa732c1393af44d16d2a4) (13-07-2018): Explicitly define state visibility
- **[`be4522b`](https://github.com/aragon/aragonOS/commit/be4522b264d2224279fbfe582f424f3c6c8d3c9b) (06-06-2018): [`Breaking`] Remove `DelegateScript` and `DeployDelegateScript` executors**
- [`b127811`](https://github.com/aragon/aragonOS/commit/b12781134497f1721d2333d36671011fd4936508) (24-04-2018): Use hardcoded constants instead of `keccak`ing strings to save gas
- [`2e77439`](https://github.com/aragon/aragonOS/commit/2e774396a204b1de5f65c1f24941d24711bb04f5) (15-05-2018): `[Breaking]` Fix incorrect role hashes in APM apps
- [`b8691e9`](https://github.com/aragon/aragonOS/commit/b8691e99363d3253df7fa9baf93023b4e45bbeca) (14-04-2018): `[Breaking]` Emit app IDs in new app proxy event
- **[`5f24c49`](https://github.com/aragon/aragonOS/commit/5f24c49656ee94edceaa9afede1314f182413f8b) (14-05-2018): Depositable proxies and escape hatches for recoverability**
- [`9b1bdd2`](https://github.com/aragon/aragonOS/commit/9b1bdd2f4277d45b7b27addbee63db5b4d0c3dbc) (15-04-2018): Remove unnecessary reimplementation of fallback in `AppProxyPinned`
- [`19e386e`](https://github.com/aragon/aragonOS/commit/19e386eba747a18cc8835619ded90fdebb356fb6) (15-04-2018): Minor gas improvements
- [`29d7d11`](https://github.com/aragon/aragonOS/commit/29d7d1161f3a762e254e1336d59e5947063d03a8) (04-04-2018): `[Breaking]` Fix app ID hashes


## `aragon-apps`

The majority of the work in `aragon-apps` has been to upgrading to `aragonOS 4`
([changeset](https://github.com/aragon/aragon-apps/pull/422/files)), including
a simplification to the `Vault` that adds native ETH support (which also had
rippling effects for `Finance`).

A small migration guide for the apps is provided in [#422](https://github.com/aragon/aragon-apps/pull/422):

- Upgrade to `pragma solidity 0.4.24`
- Upgrade to `truffle@4.1.14` and `solidity-coverage@0.5.8`; doing so requires
  that any test contracts be placed in `contracts/`
- All apps are required to be initialized before they can be used
- Unnecessary to use `isInitialized` modifier if the `auth` or `authP` modifier
  is used
- Changed import locations of `@aragon/os/contracts/lib/zeppelin/{token,math}`
  to be `@aragon/os/contracts/lib/{token,math}`
- Removed token implementations (`StandardToken` and `MinimeToken`) from aragonOS
- Apps inheriting from `AragonApp` are automatically petrified upon deployment,
  so any tests directly using the base contract will fail and need updating
  (e.g. `Finance` and `Survey`)

### General

- **[`50a841a`](https://github.com/aragon/aragon-apps/commit/50a841a15f27233ed41bd2493408a2681356a526) (23-10-2018): Large gas optimizations by only storing most `string` data in events**
- [`66ccde1`](https://github.com/aragon/aragon-apps/commit/66ccde1b393499762e5f9b8fb7cadec3bc2db2eb) (23-10-2018): Update radspec
- [`c12c59f`](https://github.com/aragon/aragon-apps/commit/c12c59f75a203654978e1ad12aefa56196f23814) (17-10-2018): Further state optimizations by packing more `uint256`s into `uint64`s
- **[`cdaee27`](https://github.com/aragon/aragon-apps/commit/cdaee275d2831168a4ce2b9843a1f62abcf8e210) (16-10-2018): Add revert reasons**
- **[`0caee4a`](https://github.com/aragon/aragon-apps/commit/0caee4a32afd129307e7ae93b367117f5dea056b) (18-09-2018): Move all protection modifiers in all (e.g. initialization) to be in externally accessible interfaces, to simplify mental model of when protection checks are needed**
- **[`89d80c4`](https://github.com/aragon/aragon-apps/commit/89d80c480092d54605da3c179db533b7f0a29b60) (18-09-2018): Use mappings instead of arrays for storage, to aid struct upgradeability**
- [`6193cc0`](https://github.com/aragon/aragon-apps/commit/6193cc019a957d0bf16cff831f114d40b7f2a2fd) (18-09-2018): Cosmetic improvements for comments, code style
- **[`dbc0990`](https://github.com/aragon/aragon-apps/commit/dbc099047077b96c5d300e2e1eeeb24bef03b685) (17-09-2018): Upgrade to `aragonOS 4` (also upgrading to `pragma solidity 0.4.24`)**
  - Also includes changes for the simplified `Vault`
- Initialization checks: [`a69551b`](https://github.com/aragon/aragon-apps/commit/a69551b977de27761e60f269381c584a0cffdf46), [`5c44f9b`](https://github.com/aragon/aragon-apps/commit/5c44f9bfb3da4284cf3440b03bf732e33742c5bc), and finally superseded by the upgrade to `aragonOS 4`
- [`5cdff73`](https://github.com/aragon/aragon-apps/commit/5cdff7370a25289637c729415c175cfe657f9a94) (24-07-2018): Explicitly define state visibility
- [`40d87c8`](https://github.com/aragon/aragon-apps/commit/40d87c8544574c72a771c6c7db28033c22d2d308) (03-04-2018): Use `SafeMath` more in all apps

### Finance

**Capability matrix:**

| Lifecycle                  |  Recoverability  |  Depositability  |
|----------------------------|:----------------:|:----------------:|
| Petrified (with Kernel)    | State impossible | State impossible |
| Petrified (without Kernel) |       False      |       False      |
| Uninitialized              |     **True**     |       False      |
| Initialized                |       False      |       False      |

Base contract will be petrified on deployment.

Depositing to the Finance's proxy is disabled, but assets can be deposited to the `finance.vault()`.

Finance provides its own custom deposit functionality that creates a record and sends funds to the vault.

**Changes**:

- Depositing
  - **[`3d6a4db`](https://github.com/aragon/aragon-apps/commit/3d6a4db62ae8fa24eee43ee824cd3b64b93fa925) (18-09-2018): Refactor depositing functionality, and ensure that native ETH has the same interface as tokens**
  - [`5009920`](https://github.com/aragon/aragon-apps/commit/5009920d38530e032c0971b6e07b6c59d0864b6d) (25-04-2018): Require deposits to have value
  - [`096f70c`](https://github.com/aragon/aragon-apps/commit/096f70cc7dd87db0f26abc680f1133dea7f8269d) (25-04-2018): Require positive value for recurring payments
- Fix budgeting
  - [`4cce038`](https://github.com/aragon/aragon-apps/commit/4cce03811071dd1aef2f247ca7440d659bc2de26) (01-08-2018): Add `hasBudget` to `auth` modifiers for `CHANGE_BUDGETS_ROLE`
  - [`2f4813d`](https://github.com/aragon/aragon-apps/commit/2f4813d69b2566321c3faf3e6b0bf36ac7982a3a) (24-07-2018): Don't use `transitionsPeriod` on `getBudget()` as getters should be constant
  - [`6eefcc6`](https://github.com/aragon/aragon-apps/commit/6eefcc6b5a10eb7e3abd9266aa434308654bfa3c) (24-07-2018): Set the budget to 0 when removing a budget
  - [`f10105f`](https://github.com/aragon/aragon-apps/commit/f10105f966da4bfd4d55c3f641dc271aa5d7b860) (25-04-2018): Expose `getRemainingBudget()` and only return budget settings from `getBudget()`
- Improve period transitions
  - **[`f17bf63`](https://github.com/aragon/aragon-apps/commit/f17bf632eb56d02224cbf3c1ab0e46e74974f291) (26-07-2018): Remove limit on number of period transitions per transaction**
  - [`29b1662`](https://github.com/aragon/aragon-apps/commit/29b1662c5584875717b1e78ec011c137bc697556) (24-07-2018): Add `transitionsPeriod` to fallback
  - [`ccf9883`](https://github.com/aragon/aragon-apps/commit/ccf9883f2abb579211f3349e67cbbf24e0c758df) (26-04-2018): Set minimum period duration to 1 day
  - [`8a2f035`](https://github.com/aragon/aragon-apps/commit/8a2f035b2640b56e487c7b37cd57ee3db8b187ed) (25-04-2018): Avoid reverting on overflow when transitioning periods
  - **[`c36b8e9`](https://github.com/aragon/aragon-apps/commit/c36b8e939e83db8569dce3eeae24a36141bc3c2c) (25-04-2018): Refactor `tryTransitionAccountingPeriod()` into a loop instead of recursion**
- Misc
  - [`7e3303a`](https://github.com/aragon/aragon-apps/commit/7e3303a5105fdc6b18b909ebf69e123edad604a8) (25-10-2018): Add comments explaining why `setPaymentStatus()` doesn't transition periods
  - [`3e97d90`](https://github.com/aragon/aragon-apps/commit/3e97d901d5e8aeb0262fe5586a1a94242e794af4) (25-10-2018): Radspec adjustments
  - [`ebc5b04`](https://github.com/aragon/aragon-apps/commit/ebc5b04f9fb5445ca339395f8d42cbb10e90fec4) (16-10-2018): Rename `setPaymentDisabled()` to `setPaymentStatus()`, and rename role to `MANAGE_PAYMENTS_ROLE` to better reflect capability
  - [`9b29427`](https://github.com/aragon/aragon-apps/commit/9b294278245fb97c46c872184e18bbc31da5cb63) (19-09-2018): Optimize storage variables by consistently using `uint64`
  - [`39c12b3`](https://github.com/aragon/aragon-apps/commit/39c12b359ba0a5bcdb81ab7ca975e3a72d1b0fb7) (18-09-2018): Make uint constants internal
  - [`c10c08d`](https://github.com/aragon/aragon-apps/commit/c10c08da2a56bbca9f4f6fff69bc0aab8723faea) (18-09-2018): Reorder state variables
  - [`9b75bc8`](https://github.com/aragon/aragon-apps/commit/9b75bc8b0b4c47b72a47a0e950af2b062315e312) (24-07-2018): Make fallback external
  - [`61335b8`](https://github.com/aragon/aragon-apps/commit/61335b8ccd656714defad1692cd33c8128be7ccb) (25-04-2018): Pass amount to `auth` check when executing recurring payment
  - [`a52f369`](https://github.com/aragon/aragon-apps/commit/a52f369d625657a0fc5fa5ec0c49f77d2a754bc6) (25-04-2018): Include amount in recorded transaction event
  - [`7b30e2c`](https://github.com/aragon/aragon-apps/commit/7b30e2cc46a18fd96ed7735e9d08f124a23cb156) (25-04-2018): Include payment repeat number in recorded transactions
  - [`f424938`](https://github.com/aragon/aragon-apps/commit/f424938bb6bef977844daf88e653aac636d3e242) (25-04-2018): Only allow a recurring payment to be created if it can be executed at least once

### Token Manager

**Capability matrix:**

| Lifecycle                  |             Recoverability            |  Depositability  |
|----------------------------|:-------------------------------------:|:----------------:|
| Petrified (with Kernel)    |            State impossible           | State impossible |
| Petrified (without Kernel) |                 False                 |       False      |
| Uninitialized              |                 False                 |       False      |
| Initialized                | **True (only for non-managed token)** |       False      |

Base contract will be petrified on deployment.

**Changes**:

- **[`3b2ec3c`](https://github.com/aragon/aragon-apps/commit/3b2ec3c3aada78f319ba2d4d4d1aa8c20a8facda) (18-09-2018): Math optimizations to remove unnecessary usages of SafeMath**
- [`7ea3c53`](https://github.com/aragon/aragon-apps/commit/7ea3c532d664c9b314e914387029b8add56c6bda) (18-09-2018): Cosmetic function reordering
- **[`7c0ef11`](https://github.com/aragon/aragon-apps/commit/7c0ef119600aae61635fd8b50d1d234af60cca87) (18-09-2018): Remove logging of token holders**
- [`671b400`](https://github.com/aragon/aragon-apps/commit/671b4001ec187569ddda07857203a6aec5c2b1d0) (18-09-2018): Remove unnecessary function for getting vesting length
- **[`389fcdb`](https://github.com/aragon/aragon-apps/commit/389fcdb63d2c2c55f70f0e36247ee24512fe669f) (17-09-2018 as part of upgrade to `aragonOS 4`): Disable recoverability for managed token**
- [`4f2d9a7`](https://github.com/aragon/aragon-apps/commit/4f2d9a7be4d7330b0dd882a7b9fab41a29011737)
  (25-04-2018): Add more information to vesting events
- **[`95635e3`](https://github.com/aragon/aragon-apps/commit/95635e32c373474e9eb04036e3d7f706b4f8368e) (25-04-2018): Offload all responsibility for handling untrasferable tokens to the Minime token**

### Vault

The `Vault` has been completely redone and simplified. The current vault is
intended to only hold ETH and ERC20 tokens, with simple access controls for
transferring held funds.

**Capability matrix**:

| Lifecycle                  |  Recoverability  |  Depositability  |
|----------------------------|:----------------:|:----------------:|
| Petrified (with Kernel)    | State impossible | State impossible |
| Petrified (without Kernel) |       False      |       False      |
| Uninitialized              |       False      |       False      |
| Initialized                |       False      |     **True**     |

Base contract will be petrified on deployment.

**Changes**:

- **[`23057c4`](https://github.com/aragon/aragon-apps/commit/23057c4c09ee40461fe10b7be9dde801e4312bd4) (16-10-2018): Only transfer ETH with `.transfer()` rather than an arbitrary `.call()` with data**
- [`d8d70e3`](https://github.com/aragon/aragon-apps/commit/d8d70e3b05040c80d62423729b51d31050d55820) (16-10-2018): Remove unnecessary `_from` parameter as it's always `msg.sender`
- **[Original changeset](https://github.com/aragon/aragon-apps/pull/292/files), which has been superseded by the [upgrade to `aragonOS 4`](https://github.com/aragon/aragon-apps/pull/422/files)**

### Voting

**Capability matrix**:

| Lifecycle                  |  Recoverability  |  Depositability  |
|----------------------------|:----------------:|:----------------:|
| Petrified (with Kernel)    | State impossible | State impossible |
| Petrified (without Kernel) |       False      |       False      |
| Uninitialized              |     **True**     |       False      |
| Initialized                |     **True**     |       False      |

Base contract will be petrified on deployment.

**Changes**:

- [`6addb83`](https://github.com/aragon/aragon-apps/commit/6addb833af3b6f8c654223b365894fb6340169a6) (23-10-2018): Rename `totalVoters` to `votingPower` for clarity and consistency
- [`5621d4f`](https://github.com/aragon/aragon-apps/commit/5621d4fb46cf7db9082876f94d69687d6480cd46) (16-10-2018): Only allow votes to be created if the token snapshot is positive
- [`0e8f3a5`](https://github.com/aragon/aragon-apps/commit/0e8f3a5beba2637a8211822b20866bf331b50645) (08-10-2018): Tweak radspec
- **[`a1050d9`](https://github.com/aragon/aragon-apps/commit/a1050d9c5a87800a68f95cabe85760ddf363cc50) (19-09-2018): Change voting thresholds to use strict inequality checks (rather than "or equal to" checks) to better mimic real world use cases**
- **[`738387c`](https://github.com/aragon/aragon-apps/commit/738387c34d2e881fb2424b0cd08809e0a8ac73ec) (18-09-2018): Allow the required support threshold to be changed**, needed for [Multisigs, when adding more addresses](https://github.com/aragon/aragon-apps/issues/270)
- **[`d946356`](https://github.com/aragon/aragon-apps/commit/d94635648b30a60f3f8a84f4b8e338887ca0918a) (17-09-2018): Add parameter when creating a new vote whether it should automatically execute when possible**
- [`79e9aec`](https://github.com/aragon/aragon-apps/commit/79e9aec2c5aca33cac207e6d50eb487140a1a8e9) (17-09-2018): Cosmetic reordering of quorum sanity checks
- **[`a149c05`](https://github.com/aragon/aragon-apps/commit/a149c0580b9c449177ec74d0565651209a6ad8e5) (16-05-2018): Fixes for calculating if a vote passed its thresholds**
- [`db615e7`](https://github.com/aragon/aragon-apps/commit/db615e7535757feb9581a4b29d040573fae67a06) (23-04-2018): Allow a vote to be created but not voted on immediately by the creator


## Deployments

We now document our deployments in [`aragon/deployments`](https://github.com/aragon/deployments).

### User-facing Contracts

Contracts inheriting from `AragonApp` are meant to be deployed by third-party
developers, to be installable by organizations to extend their functionality.
Our official apps, `aragon-apps`, include the `Finance`, `TokenManager`,
`Vault`, and `Voting` contracts that will be petrified on deployment and only
usable behind a proxy (either `AppUpgradeableProxy` or `AppPinnedProxy`) by
users who create an organization.

`aragonOS` includes two other applications inheriting from `AragonApp`–the
`ACL` and `EVMScriptRegistry`–that will be petrified on deployment and only
usable behind a proxy by users. By default, the `EVMScriptRegistry` will
include a reference to a deployed `CallsScript` executor, that includes the
logic for sending calls scripts (essentially batched function calls).

The `Kernel` contract in `aragonOS` will be the backbone for each organization,
and its base contract will also be petrified on deployment so as to force users
to only use it behind a proxy (`KernelProxy`).

Finally, `aragonOS` also includes a number of factory contracts (`DAOFactory`,
`EVMScriptFactory`) that will be deployed and used directly by other factories
(e.g. those in [`DAO-kits`](https://github.com/aragon/dao-kits)) to create
organizations for users. See `aragonOS/scripts/deploy-daofactory.js` for how
these factories will be deployed.

**For the most part,** we foresee most users interacting with only the deployed
factories to create organizations through a web frontend. These factories will
atomically and deterministically create, initialize, and set up permissions on
the organization and its installed applications in one transaction, to avoid
any potentially dangerous states (e.g. a contract not being initialized or set
up properly). Users should not be deploying their own base contracts, unless
they specifically desire to do so, and it will be their responsibility to
ensure those contract are correctly used.

After using a factory, users will interact with the application proxies
installed on their organizations for functionality like depositing ETH or
tokens, voting, etc. Users may also install new applications, although at this
point only technical users will access this functionality as it requires either
sending raw transactions or using
[`aragon-cli`](http://github.com/aragon/aragon-cli).

### Aragon Package Manager

The Aragon Package Manager ("APM") is meant to be a generic on-chain repository
of contracts and associated code. For more information, see [Deploying and Distributing Aragon Core](https://blog.aragon.org/deploying-and-distributing-aragon-core-11e70cbc9b50/).

Right now, all the code for APM lives in `aragonOS`.

The `AragonApp`s comprising the Aragon Package Manager, `APMRegistry` and
`Repo`, will be deployed and used behind proxies by a "Aragon Package Manager"
DAO.

`aragonOS` includes the `ENSFactory` and `APMRegistryFactory` contracts to
create new instances of APM. See `aragonOS/scripts/deploy-beta-ens.js` and
`aragonOS/scripts/deploy-beta-apm.js` for how these factories will be deployed.