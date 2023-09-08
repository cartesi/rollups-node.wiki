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
It might be necessary to run the PostgreSQL database regardless, depending on how the Node architecture evolves.
This mode is helpful to reduce the costs of the validator when running the node.

## Single Container

We should be able to run the node in a single container to make it easier to run the node locally.

## End-to-end tests

End-to-end tests should run the whole node and its dependencies to verify that everything works together correctly. 

## Support multiple DApps

The node should support multiple DApps at once by providing a new HTTP API to insert and remove DApps dynamically.
We should add another level to the GraphQL API so it is possible to query inputs and outputs from multiple DApps simultaneously.

## Output Unification

The node should comply with the changes of https://github.com/cartesi/rollups-contracts/issues/42.

## Rollups Lambda

The node should comply with the changes of the Cartesi Lambda.
In Lambda, the Cartesi machine restarts at every input, starting from a clean slate.

## Change programming language

The node is written in Rust, a very performant and safe language.
However, using Rust comes with developers spending a lot of time on idiosyncrasies.
In https://github.com/cartesi/rollups-node/issues/72, we decided to use Go as the next programming language for the node.

## Refactor server-manager

We want to rewrite the server-manager functionality inside of the node.
Once we do that, the node will interact directly with the Cartesi Machine instead of using a layer on top of that.

## Remove Redis

By removing Redis, we reduce the dependency on external services, making deploying the node on the cloud and running it locally more accessible.
We still have to investigate whether we can replace Redis only with Postgres or if we should change the database as well.

## Support file database

Running the node without service dependencies (e.g., Postgres) should be easy.
We should add the possibility of storing the Node data in a file database such as SQLite.

## Improve Distribution

We should improve how the node is distributed to end users.
One option would be running it in the browser, which involves creating a simplified node version.
Another option is distributing binaries for the most common systems.
Go will help us do the second option.