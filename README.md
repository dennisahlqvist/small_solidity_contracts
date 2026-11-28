# Small Solidity Contracts

Two unrelated Solidity contracts kept in one repository. The author described the repo as "Many small solidity contract, not worth creating separate repos for." The sources were written earlier than the commits that added them (17 October 2022): `hardwareToken.sol` is dated November 2016, and `TenXRewards.sol` is dated April 2020.

The tree is these two files and this README. There is no package manifest, no Hardhat, Foundry, or Truffle config, no deploy script, and no license file.

| File | Contract | Solidity | Role |
| --- | --- | --- | --- |
| [`hardwareToken.sol`](hardwareToken.sol) | `HardwareToken` | no pragma; syntax accepted by 0.3.6 | Queue an external token transfer, then trigger it by sending wei |
| [`TenXRewards.sol`](TenXRewards.sol) | `unclaimedPay` | `0.5.4` exactly | Show another contract's unclaimed rewards through `balanceOf` |

## hardwareToken.sol

Author's note: a contract for handling ERC-20s on a Ledger Nano S when only Ether was supported. Written November 2016. Canceled due to native implementation.

`HardwareToken` stores a signer, an external token, and three parallel arrays of queued transfers. The owner appends a row with `transfer`. The signer later sends the contract a wei amount equal to that row's index. The fallback treats `msg.value` as the index and calls `transfer` on the external token.

The file also declares `tokenInterface`, the external token's call surface (`totalSupply`, `balanceOf`, `transfer`, `transferFrom`, `approve`, `allowance`). This contract calls only `totalSupply`, `balanceOf`, and `transfer`. `tokenInterface` has no bytecode.

### Pragma

None. The source uses a constructor named `HardwareToken`, `throw`, `suicide`, `constant` functions, and a bare `function()` fallback. The modifiers end with a bare `_` placeholder. Solidity 0.4.0 (September 2016) required that placeholder to be written `_;`, so 0.4 and later compilers reject this file. It compiles with Solidity 0.3.6 (commit `3fc68da5`), the last 0.3 release. On 0.3.6 there is no `payable` keyword, so a call can carry ether. That is what the fallback's use of `msg.value` depends on.

### Constructor

`HardwareToken()` sets:

- `owner` to `msg.sender`. Source comment: `act 1 testnet`.
- `signer` to `0x7a1EF2b59246bCb69931314332FfDd75659B4943`. Source comments: `hardwarewallet` and `acc 2 testnet`.
- `token` to `tokenInterface(0x5B8026BBD5954e060cF152206Ae226782fB74FA5)`. Source comment: `test token`.

The constructor then pushes two placeholder rows, indices 0 and 1, each with the zero address, amount 0, and `transactionSigned == false` (`for (uint i = 0; i <= 1; i++)`). The first row appended by `transfer` is therefore index 2.

`owner`, `signer`, `transactionReciver`, `transactionAmount`, and `transactionSigned` are public. The array getters take an index and return one element. `token` has no visibility and no getter.

### Key functions

On 0.3.6, functions with no visibility specifier are public.

| Function | Caller | Behavior |
| --- | --- | --- |
| fallback `function()` | `signer`; any other sender hits `throw` | `msg.value == 1` runs an empty body (the signer-update code, and a `msg.value == 2` branch, are comments) and leaves that wei in the contract. Any other value is an array index. When that row has a non-zero receiver, a non-zero amount, and `transactionSigned` is false, the fallback sets `transactionSigned` to true and calls `token.transfer`. After that check, it `send`s `msg.value` back to `msg.sender`. |
| `transfer(address _to, uint256 _value)` | `onlyOwner` | Appends `_to`, `_value`, and `false` to `transactionReciver`, `transactionAmount`, and `transactionSigned`. Returns `true`. Source comment: `todo fixme!`. |
| `totalSupply()` | anyone | Returns `token.totalSupply()`. |
| `balanceOf(address _owner)` | anyone | Returns `token.balanceOf(this)`. `_owner` is unread. |
| `kill()` | `onlyOwner` | `suicide(owner)`. |
| `claimEtherOwner(uint amount)` | `onlyOwner` | Sends `amount` wei to `owner`. `throw` if `send` returns false. |
| `claimEtherSigner(uint amount)` | `onlyOwner` | Sends `amount` wei to `signer`. `throw` if `send` returns false. |
| `addGasEther()` | anyone | Returns `true`. |

`uintInArray` is private and has no callers. The `onlySigner` modifier is unused. Its condition is `msg.sender != owner`, the same check as `onlyOwner`. The fallback is the function that compares `msg.sender` with `signer`.

### Addresses in the source

These are literals in the file. The repo has no deployment address for `HardwareToken`.

| Address | Where it is used |
| --- | --- |
| `0x7a1EF2b59246bCb69931314332FfDd75659B4943` | `signer` |
| `0x5B8026BBD5954e060cF152206Ae226782fB74FA5` | external token |

### Caveats

- The signer selects a row by the amount of wei in a plain ether transfer. Index 2 is the first queued transfer, index 3 the second, and so on. Index 1 is the empty branch above. Index 0 is the other placeholder; a call with `msg.value == 0` reaches it, fails the non-zero receiver check, and `send`s 0.
- An index past the end of the arrays `throw`s while the condition is evaluated, before the refund. `throw` reverts the call and consumes the remaining gas.
- `msg.sender.send(msg.value)` runs for every in-range value other than 1 wei, whether or not a token `transfer` ran. Solidity 0.3.6 reports a warning that the return value is unused. It compiles `send` as a call with a zero gas argument, so a nonzero value arrives with the EVM's 2300 gas stipend and a zero value arrives with no gas. A false return leaves the wei in the contract. If `token.transfer` already returned true, `transactionSigned` stays set.
- `transfer` only appends a row. It returns `true` without calling the token and without checking a balance.
- `balanceOf` reports this contract's external-token balance for every `_owner`.
- The file declares no events, so a queued row's index is not logged.
- The public array getters return one element. No function returns the number of rows.
- `kill` sends this contract's ether to `owner` and removes its code. It does not call `token.transfer`, so the external token's balance for this address stays where it is.
- `claimEtherSigner` is callable by `owner`. `addGasEther` does not forward or record ether; on 0.3.6 a caller can still attach ether to that call, and the ether stays in the contract.
- `transactionReciver` is spelled that way in the source.

## TenXRewards.sol

Author's note: a contract for displaying unclaimed staking rewards in wallets. Written April 2020. Deployed on mainnet. The deployment address of this contract is not in the repo.

The contract is named `unclaimedPay`. It publishes token-like metadata and implements `balanceOf` by reading `unclaimedRewards` on a separate contract. It holds no reward accounting of its own and has no transfer function.

### Pragma

`pragma solidity 0.5.4;` — Solidity 0.5.4 only.

### State

| Name | Kind | Value |
| --- | --- | --- |
| `name` | `string public constant` | `"unclaimedPayTokens"` |
| `symbol` | `string public` | `"ucPAY"`. No function assigns it again. |
| `decimals` | `uint8 public` | `18`. No function assigns it again. |
| `tenXRewardAdress` | `address` | `0xF5d49387EcFA36bD2BF047d9E72344A2b3afBB72`. Source comment: `mainnet`. No function assigns it again. |

`Rewards` is an interface with one function, `unclaimedRewards(address _payee) external view returns (uint)`. `tenXRewardsContract` is that interface bound to `tenXRewardAdress`.

### Key functions

| Function | Behavior |
| --- | --- |
| `name()`, `symbol()`, `decimals()` | Public getters for the values above. |
| `balanceOf(address who) external view returns (uint256)` | Returns `tenXRewardsContract.unclaimedRewards(who)`. |
| fallback `function() external` | Not payable. If `msg.sender` is `0x8A4e7a4CED7a9f9CDc3B8FC783A572A186FeCEBf`, calls `selfdestruct(msg.sender)`. Any other sender fails the `require`. |

### Addresses in the source

| Address | Where it is used |
| --- | --- |
| `0xF5d49387EcFA36bD2BF047d9E72344A2b3afBB72` | Rewards contract read by `balanceOf`. Comment in source: `mainnet`. |
| `0x8A4e7a4CED7a9f9CDc3B8FC783A572A186FeCEBf` | The only address that can `selfdestruct` this contract. |

### Caveats

- `balanceOf` returns whatever `unclaimedRewards` returns for `who`. A change in that contract changes the number this contract reports. This contract does not store balances, and it has no function that claims or pays the reward.
- `decimals` is 18 here, so a wallet scales that integer by 18 decimal places.
- The compiled ABI is `name`, `symbol`, `decimals`, `balanceOf`, and a non-payable fallback. There is no `totalSupply`, `transfer`, `approve`, `transferFrom`, or `allowance`, and there are no events. A wallet can display the balance it reads; a transfer of `ucPAY` has no function to call.
- If `unclaimedRewards` reverts, `balanceOf` reverts.
- The fallback rejects any call that includes ether. `selfdestruct` still forwards this contract's ether balance to that caller. No function in the file is payable, so ether can sit here only if it was forced in, for example by `selfdestruct` from another contract. After `selfdestruct`, the metadata and `balanceOf` are gone.

## Compiling and deploying

Nothing in the repo installs a compiler or deploys a contract. The steps below are a suggestion for the sources as they are. Run the `npm` command in a scratch directory so it does not add a manifest to this repo.

`TenXRewards.sol` needs Solidity 0.5.4+commit.9549d8ff. In Remix, select that compiler and compile the file. With a local 0.5.4 `solc`:

```bash
solc --bin --abi TenXRewards.sol
```

The bytecode is for `unclaimedPay`. The `Rewards` interface has an empty binary.

`hardwareToken.sol` needs Solidity 0.3.6+commit.3fc68da5. In Remix, select that compiler. Locally:

```bash
npm install solc@0.3.6
npx solcjs --bin --abi -o out hardwareToken.sol
```

`out/HardwareToken.bin` is the contract to deploy. `out/tokenInterface.bin` is empty. On Node 22 this old compiler build prints an asm.js warning; the compile still writes the `.bin` and `.abi` files. Solidity 0.4 and later stop at the bare `_` in the modifiers.

Neither contract takes constructor arguments. Deploying means submitting that bytecode from an account you control. Remix's deploy panel is enough. `HardwareToken` sets `owner` to that account and keeps the signer and token addresses hardcoded above. The author's note says `unclaimedPay` was deployed on mainnet; the address of that deployment is not in this repo.
