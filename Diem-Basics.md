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

### 1. Create multiple validator nodes

For examples, to run 4 validator nodes, under `diem/` run 

`cargo run -p diem-swarm -- -n 4 -c <persistent path (has to be a absolute)> --diem-node ./target/debug/diem-node`.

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

### 2. Start a client and connect it a validator node

To run a client connecting with one of the created validator nodes, use the output from above to start a diem-client in another terminal:

`cargo run -p cli -- -u http://localhost:<port#> -m "/var/folders/5h/ssgynpwx7818hzb95pw0symm0000gn/T/a9c25ef6a3e0ecc8ce3d75f7e713817b/mint.key" --waypoint 0:6e373d1a38ae54c98fe28404839ef32a7d6c5b29c743c032f550d5619c11f5c5 --chain-id 4`

The `<port#>` should be replaced with one of `localhost:60953,localhost:60969,localhost:60985,localhost:61001` to connect to the corresponding validator node.

---

## Execute a transaction

Once the client connects to a node on the testnet, you will see the following output. 

```
usage: <command> <args>

Use the following commands:

account | a
    Account operations
query | q
    Query operations
transfer | transferb | t | tb
    <sender_account_address>|<sender_account_ref_id> <receiver_account_address>|<receiver_account_ref_id> <number_of_coins> <currency_code> [gas_unit_price_in_micro_diems (default=0)] [max_gas_amount_in_micro_diems (default 400_000)] Suffix 'b' is for blocking.
    Transfer coins from one account to another.
info | i
    Print cli config and client internal information
help | h
    Prints this help
quit | q!
    Exit this client


Please, input commands:

diem%
```

### 1. Create accounts for two users

```
diem% account c
>> Creating/retrieving next local account from wallet
Created/retrieved local account #0 address e03c591067c4a3c446217649afde6375
...
diem% account c
>> Creating/retrieving next local account from wallet
Created/retrieved local account #1 address 55532db137db047e03ee8ac4be6eb610
```

> 0 or 1 is the index for each account (Alice and Bob).
> The hex string is the address of each account.
> 
> Note that the index is just a way to refer to a certain account, while it's meaningless to the blockchain. An account will be created on the blockchain only when fake Diem Coins are added to Alice’s account or transferred to Alice’s account via a transfer from another user. 

Check accounts that have been created by cmd `account list`.

### 2. Add fake Diem coins to these two accounts

Mint fake Diem coins (e.g., 110) and add them to Alice's account:

```
diem% account mint 0 110 XUS
```

> 0 is the index of Alice’s account.
> 110 is the amount of fake Diem Coins to be added to Alice’s account.
> XUS is the currency code for the fake Diem Coins

Then similarly, mint fake Diem coins (e.g., 52) and add them to Bob's account:

```
diem% account mint 1 52 XUS
```

Check the balance in account of index n by cmd `query balance n`.

### 3. Submit a transaction

Check the sequence number of account of index n by cmd `query sequence n` or you can also see the information by `account list`.

Since no transactions from either Alice’s or Bob’s account has been executed so far, you'll find that the sequence numbers for both Alice’s and Bob’s accounts are 0.

Try submitting a transaction to transfer 10 Diem Coins from Alice’s account to Bob’s account by running

```
diem% transfer 0 1 10 XUS
```

> 0 is the index of Alice’s account.
> 1 is the index of Bob’s account.
> 10 is the number of fake Diem Coins to transfer from Alice’s account to Bob’s account.

You'll get output on success:
```
>> Transferring
Transaction submitted to validator
To query for transaction status, run: query txn_acc_seq 0 0 <fetch_events=true|false>
```

Then you can retrieve the information about the submitted transaction by cmd like `query txn_acc_seq 0 0 true`.

> The 1st 0 is the index of the sender account, i.e., Alice's account here.
>
> The 2nd 0 is the sequence number of the account.

After the transfer, you can observe that the sequence number of the sender (Alice's) account has changed from 0 to 1, which indicates that one transaction has been sent from Alice’s account so far. The sequence number for Bob’s account (index 1) is still 0, which indicates that no transaction has been sent from Bob’s account so far. Every time a transaction is sent from an account, the sequence number is incremented by 1.

Check the balance in account of index n by cmd `query balance n`.

Check the state of account of index n by cmd `query account_state n`.


## Save wallet
In Diem cli via cmd 'account save <filename>'. For example 'account save <./account_pool>'

## Recover wallet
In Diem cli via cmd 'account recover <filename>'. For example 'account recover <./account_pool>'

---
## Todos

- [ ] Read papers 

[Libra](https://arxiv.org/pdf/1912.05241.pdf) 

[Towards Scalable Systems for
Securities on Blockchains](https://chairefintech.uqam.ca/wp-content/uploads/2021/12/2ADP-Kaiwen-Zhang-Rapport-final16911.pdf)

- [ ] Client vs. Full node