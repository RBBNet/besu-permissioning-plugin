# On-Chain Permissioning Plugin for Hyperledger Besu

A Besu plugin that lets permissioned networks use smart contracts to decide which peers may connect and which transactions may proceed.

It restores and modernizes the on-chain permissioning capabilities using an Ingress-Proxy-Rules smart contract pattern.

## Features

- **Transaction Permissioning:** Validates transaction sender, target, value, gas, and payload against dynamic smart contract rules (`transactionAllowed`).
- **Node Connection Permissioning:** Validates P2P connection handshakes between nodes supporting both V1 tripwire smart contracts (`connectionAllowed(bytes32,...)`) and V2 per-enode contracts (`connectionAllowed(string,string,uint16)`).
- **In-Memory EVM Simulation:** Queries smart contract state using `TransactionSimulationService` against the pending/latest block head — zero external HTTP dependencies, zero state mutations.
- **Fail-Close Security:** Strict fail-close design; any configuration error, invalid ABI payload, or simulation exception automatically rejects unauthorized transactions and node connection attempts.
- **Prometheus Metrics:** Exposes transaction and node connection permissioning counters:
  - `besu_permissioning_transactions_checked_total`, `besu_permissioning_transactions_permitted_total`, `besu_permissioning_transactions_denied_total`
  - `besu_permissioning_nodes_checked_total`, `besu_permissioning_nodes_permitted_total`, `besu_permissioning_nodes_denied_total`

  Transaction checks happen both when a transaction enters the pool and when a block containing it is imported, so a single permitted transaction is usually counted more than once.
- **Multi-Version Besu Compatibility:** Compatible with Hyperledger Besu 25.12.0+ and 26.x.

## Architecture

```
                  +--------------------------+
                  | Hyperledger Besu Node    |
                  +------------+-------------+
                               |
                   Permissioning Event Callback
                               |
                               v
               +---------------+---------------+
               | PermissioningPlugin           |
               +---------------+---------------+
                               |
              Resolve Rules Address via Ingress
                               |
                               v
            +------------------+-------------------+
            | TransactionSimulationService (EVM)  |
            +------------------+-------------------+
                               |
        Simulates call against latest chain state
                               |
               +---------------+---------------+
               | Smart Contracts               |
               | - Ingress Contract            |
               | - Rules Contract              |
               +---------------+---------------+
                               |
                 Return True (Permitted) / False
```

1. **Ingress Resolution:** On block transitions, the plugin queries an Ingress smart contract to resolve the active Rules contract address.
2. **Dynamic Rules Validation:** Queries `transactionAllowed()` or `connectionAllowed()` on the resolved Rules contract.
3. **Simulation Execution:** Validation is performed in-memory via `simulate()` against the chain state without submitting state-changing transactions.
4. **Fail-Close Policy:** Any resolution failure, invalid address format, or EVM execution exception immediately causes the plugin to reject the operation.

## Building from Source

From the repository root, use **JDK 21** and the included Gradle wrapper to build the plugin JAR:

```bash
./gradlew shadowJar
```

## Installation

1. **Install the JAR on each node that will enforce permissioning.** Copy the build output to the node's Besu plugins directory. For a Besu installation under `/opt/besu`, run:

   ```bash
   mkdir -p /opt/besu/plugins
   cp build/libs/besu-plugin-permissioning.jar /opt/besu/plugins/
   ```

   For a container deployment, mount the JAR into the container as shown in the [Docker Compose example](#docker-compose-example).

2. **Configure the contracts.** In the environment of the Besu process, set `BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ADDRESS` to the deployed Account Ingress address. For contract-based peer connections, also set `BESU_PERMISSIONS_NODES_CONTRACT_ADDRESS` to the Node Ingress address and select the matching interface version. See [Environment variables](#environment-variables) for defaults and [initial sync](#node-permissioning-during-initial-sync) for peer configuration.

3. **Restart Besu** with its existing network configuration. Check the startup logs for `On-Chain Permissioning Plugin started.` and confirm the logged Ingress addresses match your deployment.

> [!IMPORTANT]
> **Rolling upgrades from Besu 25.x to 26.6 on QBFT or IBFT 2.0 networks.** Before restarting each upgraded node, enable legacy encoding with `--Xbft-legacy-protocol-encoding=true` or `BESU_XBFT_LEGACY_PROTOCOL_ENCODING=true`. This lets upgraded validators exchange consensus messages with peers still running 25.x. Apply the flag on the 26.6 side of the upgrade. When running Besu 26.6 directly on the host, use Java 25 or later. [Besu 26.6.0 release notes](https://github.com/besu-eth/besu/releases/tag/26.6.0)

## Configuration

### Environment Variables

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ADDRESS` | Yes | — | Hex address of Account Ingress smart contract (e.g. `0x...8888`) |
| `BESU_PERMISSIONS_NODES_CONTRACT_ADDRESS` | Optional | — | Hex address of Node Ingress smart contract. If omitted, node permissioning operates in explicit fail-close mode. |
| `BESU_PERMISSIONS_NODES_CONTRACT_VERSION` | Optional | `1` | Node contract interface version (`1` for V1 tripwire, `2` for V2 per-enode ABI-encoded bool). |
| `BESU_PERMISSIONS_SIMULATION_GAS_LIMIT` | Optional | `3000000` | Gas limit allocated for in-memory contract simulation calls. |
| `BESU_PERMISSIONS_FIXED_NODES` | Optional | — | Comma-separated enode URLs permitted while the node has not yet reached sync, in addition to `static-nodes.json` in the data path, `BESU_BOOTNODES` and the genesis bootnodes. See [Node permissioning during initial sync](#node-permissioning-during-initial-sync). |

Configuration is validated when the plugin registers. A missing `BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ADDRESS`, a zero address or an invalid value in any of the first four variables above makes the plugin throw and **Besu aborts startup** with a message listing every problem. Do not enable `--plugin-continue-on-error`: with it, Besu would start **without** the plugin, that is, without any on-chain permissioning.

### Node permissioning during initial sync

While a node syncs, its local chain state is old, so the node permissioning contract cannot be evaluated against the current state of the network. Like Besu's former native on-chain permissioning, the plugin handles this window explicitly:

- **Until the node first reaches sync**, only outbound connections to fixed nodes are permitted, without calling the contract. Inbound connections are refused.
- **After the node reaches sync**, every connection is decided by the contract.

Fixed nodes are read from:

- `static-nodes.json` in the data path;
- `BESU_BOOTNODES`;
- `BESU_PERMISSIONS_FIXED_NODES`;
- `config.discovery.bootnodes` in the file set in `BESU_GENESIS_FILE`. As in Besu, these bootnodes are ignored when `BESU_BOOTNODES` is set or `BESU_DISCOVERY_ENABLED=false`.

The node's own enode is ignored if it is listed.

The plugin cannot read options given on the command line or in a TOML config file. Set `BESU_PERMISSIONS_FIXED_NODES` when:

- the static nodes file is outside the data path (`--static-nodes-file`);
- bootnodes or the genesis file are given on the command line or in a TOML config file.

If the genesis file declares bootnodes, use the environment variables above, not the command line or a TOML config file, to replace the bootnodes or to disable discovery. Otherwise the plugin still treats the genesis bootnodes as fixed nodes.

If no fixed node is configured, or the plugin cannot determine the local node ID (read from the Besu security module selected by `BESU_SECURITY_MODULE`, default `localfile`), every connection is decided by the contract, also during sync.


### Docker Compose Example

To choose a Besu image, set `IMAGE_BESU` in the `.env` file next to `compose.yaml`. Replace `<tag>` with the image tag used by your network:

```dotenv
IMAGE_BESU=hyperledger/besu:<tag>
```

Merge these settings into your existing Besu service and replace the example Ingress addresses with your deployed addresses.

```yaml
services:
  besu:
    image: ${IMAGE_BESU:-hyperledger/besu}
    container_name: besu-permissioned-node
    environment:
      # Optional: require the permissioning plugin at startup.
      # BESU_PLUGINS: "PermissioningPlugin"
      BESU_PERMISSIONS_ACCOUNTS_CONTRACT_ADDRESS: "0x0000000000000000000000000000000000008888"
      BESU_PERMISSIONS_NODES_CONTRACT_ADDRESS: "0x0000000000000000000000000000000000009999"
      BESU_PERMISSIONS_NODES_CONTRACT_VERSION: "1"
    volumes:
      - ./build/libs/besu-plugin-permissioning.jar:/opt/besu/plugins/besu-plugin-permissioning.jar:ro
    ports:
      - "8545:8545"
      - "30303:30303"
```

By default, Besu loads all plugins it discovers in the plugins directory. Uncomment `BESU_PLUGINS` to load only the plugins you list and require them at startup. Keep the JAR mounted and include every other plugin the node needs in the same comma-separated list. Names are case-sensitive. If Besu cannot find a listed plugin, startup fails. [Besu plugin configuration](https://docs.besu-eth.org/public-networks/reference/options#plugins)

#### Optional setting for a mixed-version BFT network

QBFT and IBFT 2.0 validators exchange consensus messages to agree on the next block. Besu 25.x peers expect the older message encoding and can fail to decode messages from upgraded nodes (`RLPException`). Legacy encoding lets upgraded nodes send messages those peers can read. This is a Besu consensus setting and applies independently of the permissioning plugin. [Besu 26.6.0 release notes](https://github.com/besu-eth/besu/releases/tag/26.6.0)

During a rolling upgrade, enable legacy encoding on each node moving to Besu 26.6 **before it rejoins a network with 25.x peers**. Keep it enabled while any BFT peers still require the older format. Once all peers support the newer encoding, remove the setting from the upgraded nodes and restart them to use the default. For a new network running entirely on 26.6, use the default from the start.

To enable legacy encoding in Compose, append this entry to the upgraded node's existing `services.besu.command` list:

```yaml
    command:
      - --Xbft-legacy-protocol-encoding=true
```

Alternatively, add the equivalent variable to `services.besu.environment`:

```yaml
      BESU_XBFT_LEGACY_PROTOCOL_ENCODING: "true"
```

## Testing

Run unit tests:
```bash
./gradlew test
```

Run code formatting checks:
```bash
./gradlew spotlessCheck
```

Run automated formatting:
```bash
./gradlew spotlessApply
```

## License

This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.
