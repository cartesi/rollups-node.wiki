# Roadmap

This page hosts the Cartesi Rollups Node's roadmap, which comprises the following initiatives.
The initiatives are sorted by their priority.

## Reader and Validator Mode

The node should have the ability to run in read-only mode.
In this mode, the node reads the inputs from the blockchain, processes them with the Cartesi machine, saves the outputs in the SQL database, and provides the inspect and GraphQL APIs.
Notice that the node doesn't push the epoch claims to the blockchain in this mode.
This mode is helpful for a user who isn't the validator to read the rollup state without relying on the validator.

Conversely, the node should also provide a validator-only mode.
In this mode, the node reads the inputs, processes them, and claims the epoch to the blockchain.
The node doesn't provide the inspect and GraphQL APIs in this mode.
It might be necessary to run the PostgreSQL database regardless, depending on how the node architecture evolves.
This mode is helpful to reduce the costs of the validator when running the node.