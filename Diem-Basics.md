## Set up Diem env on local machine

Using Diem Core source code
Download and clone the Diem Core repository from GitHub (or our fork repo for experiments) and prepare your developer environment by running the following commands:

```
git clone https://github.com/diem/diem.git (git clone https://github.com/ECE1770/diem-benchmark.git)
cd diem
./scripts/dev_setup.sh
source ~/.cargo/env
```

Checkout the branch for testnet using `git checkout origin/testnet`.

Don't forget to run `cargo build` to build the project.

## Run multiple validator nodes and start clients to connect with them

1. To run multiple (e.g., 4) validator nodes, under `diem/` run 

`cargo run -p diem-swarm -- -n 4 --diem-node ./target/debug/diem-node`.

You'll get output including information required for starting the Diem CLI tool like the followings:

```
[Validator:Validator] Successfully launched Swarm
To run the Diem CLI client in a separate process and connect to the validator nodes you just spawned, use this command:
        cli -u http://localhost:60953 -m "/var/folders/5h/ssgynpwx7818hzb95pw0symm0000gn/T/a9c25ef6a3e0ecc8ce3d75f7e713817b/mint.key" --waypoint 0:6e373d1a38ae54c98fe28404839ef32a7d6c5b29c743c032f550d5619c11f5c5 --chain-id 4
To run transaction generator run:
        cluster-test --mint-file "/var/folders/5h/ssgynpwx7818hzb95pw0symm0000gn/T/a9c25ef6a3e0ecc8ce3d75f7e713817b/mint.key" --swarm --peers "localhost:60953,localhost:60969,localhost:60985,localhost:61001" --emit-tx --workers-per-ac 1
To run health check:
        cluster-test --mint-file "/var/folders/5h/ssgynpwx7818hzb95pw0symm0000gn/T/a9c25ef6a3e0ecc8ce3d75f7e713817b/mint.key" --swarm --peers "localhost:60953:60947,localhost:60969:60963,localhost:60985:60979,localhost:61001:60995" --health-check --duration 30
```

> `-m` - Diem root key path; the root (also known as a mint or faucet) key controls the account that can mint. Available in the docker compose folder under diem_root_key.

> `--waypoint` - a verifiable checkpoint into the blockchain.

> `-u` - JSON-RPC endpoint.

> `--chain-id` - uniquely distinguishes this chain from other chains.

2. To run a client connecting with one of the created validator nodes, use the output from above to start a diem-client in another terminal:

`cargo run -p cli -- -u http://localhost:<port#> -m "/var/folders/5h/ssgynpwx7818hzb95pw0symm0000gn/T/a9c25ef6a3e0ecc8ce3d75f7e713817b/mint.key" --waypoint 0:6e373d1a38ae54c98fe28404839ef32a7d6c5b29c743c032f550d5619c11f5c5 --chain-id 4`

The `<port#>` should be replaced with one of `localhost:60953,localhost:60969,localhost:60985,localhost:61001` to connect to the corresponding validator node.

---

## [Execute a transaction](https://developers.diem.com/docs/tutorials/tutorial-my-first-transaction)

After building Diem env, we then build Diem CLI client and connect the client to a validator node to the testnet by running `./scripts/cli/start_cli_testnet.sh`.


---
## Todos

- [ ] Read papers 

[Libra](https://arxiv.org/pdf/1912.05241.pdf) 

[Towards Scalable Systems for
Securities on Blockchains](https://chairefintech.uqam.ca/wp-content/uploads/2021/12/2ADP-Kaiwen-Zhang-Rapport-final16911.pdf)

- [ ] Client vs. Full node