<!--
parent:
  order: false
-->

# Cascadia

Cascadia is a Proof of Stake blockchain that runs Ethereum smart contracts. This repo holds the node software, `cascadiad`, built with the Cosmos SDK on top of Evmos v9, which in turn uses Ethermint and Tendermint.

Because it's EVM compatible, the usual Ethereum tools like MetaMask, Hardhat and ethers work with it as they are. Because it's a Cosmos chain, it can also move assets to and from other chains over IBC.

## What's specific to Cascadia

- The native token is CC (base unit `uCC`) and addresses start with `cascadia`.
- A fee distribution module, `x/feedist`, sends a set share of every EVM transaction fee to one registered contract. The contract and its share are set with `cascadiad tx feedist register [contract] [shares]`, and the feature can be switched on or off through governance.
- Everything else comes from Evmos: claims, epochs, erc20, incentives, inflation, recovery, revenue and vesting.

## Requirements

- Go 1.18 or newer
- make and git
- jq, for the local node script

## Building

```bash
git clone https://github.com/AI-pro017/cascadia-evm-chain.git
cd cascadia-evm-chain
make install
```

This puts `cascadiad` in your `$GOPATH/bin`. If you'd rather keep the binary in the repo, `make build` writes it to `./build/` instead. There's also a `Dockerfile` if you want to build an image.

## Running a local node

`init.sh` sets up a single validator test chain with the chain ID `cascadia_9000-1` and a funded test key, then starts it:

```bash
./init.sh
```

On Windows there's an `init.bat` that does the same thing. The script deletes `~/.cascadiad` before it starts, so don't run it on a machine that already has a node you care about.

Once it's running, the Ethereum JSON-RPC is available on `http://localhost:8545`, so you can point MetaMask or Hardhat at it.

## Tests

```bash
make test-unit
```

Other targets include `make test-race`, `make test-rpc` and the simulation tests (`make test-sim-*`).

## Project layout

```text
app/            Chain wiring, ante handlers and upgrade handlers (v2 to v9)
cmd/cascadiad/  The node binary
cmd/config/     Address prefixes and denominations
x/              Custom modules, including feedist
contracts/      Solidity contracts used by the modules
proto/          Protobuf definitions
docs/           Documentation site
```

## License

Cascadia is based on [Evmos](https://github.com/evmos/evmos) and is released under the Apache 2.0 license. See [LICENSE](LICENSE).
