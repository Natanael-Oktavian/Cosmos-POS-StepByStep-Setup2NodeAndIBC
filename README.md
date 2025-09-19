# Cosmos-POS-StepByStep-Setup2NodeAndIBC

Step by step create 2 block chain on 2 node and interact with Hermes IBC

Chain Name : acoin & bcoin

Node 1 Mac

Node 2 Windows


Install go, cosmos sdk, ignite cli on Mac

Install hermes on Mac
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

cargo install ibc-relayer-cli --bin hermes --locked

hermes version


ACoin

ignite scaffold chain acoin --address-prefix acoin

cd acoin    

ignite chain build

# build macOS (Intel)
GOOS=darwin GOARCH=amd64 go build -o build/acoind-darwin-amd64 ./cmd/acoind

# build macOS (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o build/acoind-darwin-arm64 ./cmd/acoind

# build Windows 64-bit
GOOS=windows GOARCH=amd64 go build -o build/acoind-windows-amd64.exe ./cmd/acoind

# build Linux 64-bit
GOOS=linux GOARCH=amd64 go build -o build/acoind-linux-amd64 ./cmd/acoind

Distribute the binary to each node (Rename to Only acoind.exe)


acoind init node1 --chain-id acoin-1

# Change all “stake” to “uacoin” in .coinname/genesis.json

# Edit app.toml
Set minimum-gas-prices = “5uacoin”

[api]
enable = true
swagger = true
address = "tcp://0.0.0.0:1319”

[grpc]
address = "localhost:9093”

# Edit config.toml

[rpc]
laddr = "tcp://0.0.0.0:26661”
pprof_laddr = "localhost:6063”

[p2p]
laddr = "tcp://0.0.0.0:26660”

# Edit client.toml
 node = "tcp://localhost:26661"


acoind keys add node1 --keyring-backend test
# Save address and mnemonic

acoind genesis add-genesis-account {address} 2000000000000uacoin

acoind genesis gentx node1 100000000000uacoin --chain-id acoin-1 --keyring-backend test

# Copy ~/.coinname/config/genesis.json to other node


On Node2

.\acoind.exe init node2 --chain-id acoin-1

# replace genesis.json with coordinator's copy (overwrite)
# (do this by copying the file you received to C:\Users\<you>\.ncoin\config\genesis.json)

# Edit app.toml
Set minimum-gas-prices = “5uacoin”
[api]
enable = true
swagger = true
address = "tcp://0.0.0.0:1319”

[grpc]
address = "localhost:9093”

# Edit config.toml

[rpc]
laddr = "tcp://0.0.0.0:26661”
pprof_laddr = "localhost:6063”

[p2p]
laddr = "tcp://0.0.0.0:26660”
 
# Edit client.toml
 node = "tcp://localhost:26661"

# create key
.\acoind.exe keys add node2 --keyring-backend test 

# capture address
.\acoind.exe keys show node2 -a --keyring-backend test 

# add genesis account so the key has funds for self-delegation
.\acoind.exe genesis add-genesis-account {address} 2000000000000uacoin

# create gentx (self-delegate amount must be <= account balance)
.\acoind.exe genesis gentx node2 100000000000uacoin --chain-id acoin-1 --keyring-backend test

# gentx file will appear at C:\Users\<you>\.coinname\config\gentx\gentx-*.json


# Send gentx files to coordinator (Mac)
~/.coinname/config/gentx/

# On Mac, after all gentxs are in ~/.ncoin/config/gentx/:

acoind genesis add-genesis-account {node2address} 2000000000000uacoin

acoind genesis collect-gentxs  

acoind genesis validate-genesis  


# Distribute final genesis.json to all nodes (overwrite)

# node-id
acoind tendermint show-node-id

# Mac: get local IP (example)
ipconfig getifaddr en0   # or: ifconfig | grep inet
# Windows: in PowerShell
ipconfig | Select-String "IPv4"

Collect results like:

d0dec27c057fb987795ab1e9ab60e5e5020ad712@192.168.207.90:26660
d2f8c35aa56d5a7223280b8bbf0c8c7545863071@192.168.207.132:26660

set persistent_peers
Edit ~/.coinname/config/config.toml on each node and set persistent_peers to a comma-separated list of other nodes:

persistent_peers = "NODEID_1@192.168.1.10:26656,NODEID_2@192.168.1.11:26656"
Example: on node2, include node1 and node3. On node1 include node2 and node3, etc.


firewall (Windows)
Allow inbound TCP port 26656 (p2p) and optionally 26657 (RPC) on the Windows machines:
PowerShell (run as Admin):

New-NetFirewallRule -DisplayName "Allow Tendermint 26656" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 26656
New-NetFirewallRule -DisplayName "Allow RPC 26657" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 26657


# Start all nodes

acoind start
Windows (PowerShell):

./acoind.exe start
  SMOKE TEST
Check account list and address : 
acoind keys list --keyring-backend test
acoind keys show node1 -a --keyring-backend test
acoind keys show node2 -a --keyring-backend test

Check balance : 
acoind query bank balances {address} -> 1.9 M acoin (100K used for validators/stake)

Check balance from rest api : 
http://localhost:1319/cosmos/bank/v1beta1/balances/{address}

- Send 1K ACoin from bob to Alice (1 ACoin fee)
 acoind tx bank send {from} {to} 1000000000uacoin --fees 1000000uacoin --keyring-backend test --chain-id acoin-1 -y

# Check validator

acoind query staking validators 

# Check staked balance

acoind keys show node1 --bech val --keyring-backend test

acoind query staking validator <valoper-address>

# Check staking rewards

acoind query distribution rewards <delegator-address>





bcoin

ignite scaffold chain bcoin --address-prefix bcoin

cd bcoin    

ignite chain build

# build macOS (Intel)
GOOS=darwin GOARCH=amd64 go build -o build/bcoind-darwin-amd64 ./cmd/bcoind

# build macOS (Apple Silicon)
GOOS=darwin GOARCH=arm64 go build -o build/bcoind-darwin-arm64 ./cmd/bcoind

# build Windows 64-bit
GOOS=windows GOARCH=amd64 go build -o build/bcoind-windows-amd64.exe ./cmd/bcoind

# build Linux 64-bit
GOOS=linux GOARCH=amd64 go build -o build/bcoind-linux-amd64 ./cmd/bcoind

Distribute the binary to each node (Rename to Only bcoind.exe)


bcoind init node1 --chain-id bcoin-1  --home ~/.bcoin

# Change all “stake” to “ubcoin” in .coinname/genesis.json

# Edit app.toml
Set minimum-gas-prices = “5ubcoin”

[api]
enable = true
swagger = true
address = "tcp://0.0.0.0:1320”

[grpc]
address = "localhost:9094”

# Edit config.toml

[rpc]
laddr = "tcp://0.0.0.0:26663”
pprof_laddr = "localhost:6064”

[p2p]
laddr = "tcp://0.0.0.0:26662”

# Edit client.toml
 node = "tcp://localhost:26663”


bcoind keys add node1 --keyring-backend test  --home ~/.bcoin
# Save address and mnemonic

bcoind genesis add-genesis-account {address} 2000000000000ubcoin  --home ~/.bcoin

bcoind genesis gentx node1 100000000000ubcoin --chain-id bcoin-1 --keyring-backend test  --home ~/.bcoin

# Copy ~/.coinname/config/genesis.json to other node

On Node2

.\bcoind.exe init node2 --chain-id bcoin-1

# replace genesis.json with coordinator's copy (overwrite)
# (do this by copying the file you received to C:\Users\<you>\.ncoin\config\genesis.json)

# Edit app.toml
Set minimum-gas-prices = “5ubcoin”
[api]
enable = true
swagger = true
address = "tcp://0.0.0.0:1320”

[grpc]
address = "localhost:9094”

# Edit config.toml

[rpc]
laddr = "tcp://0.0.0.0:26663”
pprof_laddr = "localhost:6064”

[p2p]
laddr = "tcp://0.0.0.0:26662”
 
# Edit client.toml
 node = "tcp://localhost:26663”

# create key
.\bcoind.exe keys add node2 --keyring-backend test 

# capture address
.\bcoind.exe keys show node2 -a --keyring-backend test 

# add genesis account so the key has funds for self-delegation
.\bcoind.exe genesis add-genesis-account {address} 2000000000000ubcoin

# create gentx (self-delegate amount must be <= account balance)
.\bcoind.exe genesis gentx node2 100000000000ubcoin --chain-id bcoin-1 --keyring-backend test

# gentx file will appear at C:\Users\<you>\.coinname\config\gentx\gentx-*.json


# Send gentx files to coordinator (Mac)
~/.coinname/config/gentx/

# On Mac, after all gentxs are in ~/.ncoin/config/gentx/:

bcoind genesis add-genesis-account {node2address} 2000000000000ubcoin  --home ~/.bcoin

bcoind genesis collect-gentxs    --home ~/.bcoin

bcoind genesis validate-genesis    --home ~/.bcoin


# Distribute final genesis.json to all nodes (overwrite)

# node-id
bcoind tendermint show-node-id

# Mac: get local IP (example)
ipconfig getifaddr en0   # or: ifconfig | grep inet
# Windows: in PowerShell
ipconfig | Select-String "IPv4"

Collect results like:

56d84001b919b1005be02466ba4b7987b126a28d@192.168.1.180:26662
2c2d2893b7dd04db9ac02115587048064b22e602@192.168.1.179:26662

set persistent_peers
Edit ~/.coinname/config/config.toml on each node and set persistent_peers to a comma-separated list of other nodes:

persistent_peers = "NODEID_1@192.168.1.10:26656,NODEID_2@192.168.1.11:26656"
Example: on node2, include node1 and node3. On node1 include node2 and node3, etc.


firewall (Windows)
Allow inbound TCP port 26656 (p2p) and optionally 26657 (RPC) on the Windows machines:
PowerShell (run as Admin):

New-NetFirewallRule -DisplayName "Allow Tendermint 26656" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 26656
New-NetFirewallRule -DisplayName "Allow RPC 26657" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 26657


# Start all nodes

bcoind start
Windows (PowerShell):

./bcoind.exe start
  SMOKE TEST
Check account list and address : 
bcoind keys list --keyring-backend test
bcoind keys show node1 -a --keyring-backend test
bcoind keys show node2 -a --keyring-backend test

Check balance : 
bcoind query bank balances {address} -> 1.9 M bcoin (100K used for validators/stake)

Check balance from rest api : 
http://localhost:1319/cosmos/bank/v1beta1/balances/{address}

- Send 1K bcoin from bob to Alice (1 bcoin fee)
 bcoind tx bank send {from} {to} 1000000000ubcoin --fees 1000000ubcoin --keyring-backend test --chain-id bcoin-1 -y
 bcoind tx bank send bcoin1dq63aa4r95cc4za7wrsfzxr0w377rx2az25cwd bcoin1v9ngvy8tgk8e5fygz23j244fr8xsdvaxclrpwj 1000000000ubcoin --fees 1000000ubcoin --keyring-backend test --chain-id bcoin-1 -y




HERMES
Install Hermes manually

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source $HOME/.cargo/env

cargo install ibc-relayer-cli --bin hermes --locked

hermes version

Add file ~/.hermes config.toml
[global]
log_level = "info"

[mode]
[mode.clients]
enabled = true
refresh = true
misbehaviour = true

[mode.connections]
enabled = true

[mode.channels]
enabled = true

[mode.packets]
enabled = true
clear_interval = 100
clear_on_start = true
tx_confirmation = true

[[chains]]
id = "natancoin-1"
rpc_addr = "http://127.0.0.1:26657"
grpc_addr = "http://127.0.0.1:9090"
rpc_timeout = "10s"
account_prefix = "natancoin"
key_name = "relayer"
store_prefix = "ibc"
max_gas = 3000000
gas_price = { price = 2000, denom = "unatancoin" }

  [chains.event_source]
  mode = "push"
  url = "ws://127.0.0.1:26657/websocket"
  batch_delay = "200ms"

[[chains]]
id = "cyntiacoin-1"
rpc_addr = "http://127.0.0.1:26659"
grpc_addr = "http://127.0.0.1:9092"
rpc_timeout = "10s"
account_prefix = "cyntiacoin"
key_name = "relayer"
store_prefix = "ibc"
max_gas = 3000000
gas_price = { price = 2000, denom = "ucyntiacoin" }

  [chains.event_source]
  mode = "push"
  url = "ws://127.0.0.1:26659/websocket"
  batch_delay = "200ms"


//END OF FILE

acoind keys add relayer --keyring-backend test

- address: acoin1ghcvvnwfqtqqhxtf97jn87ran4lshwdum5e3m9
  name: relayer
  pubkey: '{"@type":"/cosmos.crypto.secp256k1.PubKey","key":"Ajij4l/CWa7gAq3xBCMyCuw5MasNEtuR8HsRJ7CSLZer"}'
  type: local


**Important** write this mnemonic phrase in a safe place.
It is the only way to recover your account if you ever forget your password.

shiver agent rubber bread shadow blood point patrol lend category faith panda kitchen talk observe lamp under ripple inflict admit before love adapt polar


bcoind keys add relayer --keyring-backend test

- address: bcoin1q4wz4lx06kh2fujlr0gmkm034u70eyhfv99nrk
  name: relayer
  pubkey: '{"@type":"/cosmos.crypto.secp256k1.PubKey","key":"AphwP1MsoSCft4SI+GhJAIk716Cx2CabSIVwMLfjOX0R"}'
  type: local


**Important** write this mnemonic phrase in a safe place.
It is the only way to recover your account if you ever forget your password.

nasty error card awesome improve unable problem pencil village method seat repeat nation deposit hockey can open mass put mimic utility flame creek deliver


# For acoin
hermes keys add --chain acoin-1 --key-name relayer --mnemonic-file /Users/natanaelmr/Desktop/BACKUP/natan/Go/cosmos/relayer/acoin.txt

# For bcoin
hermes keys add --chain bcoin-1 --key-name relayer --mnemonic-file /Users/natanaelmr/Desktop/BACKUP/natan/Go/cosmos/relayer/bcoin.txt


Send token to relayer

acoind tx bank send acoin17jhj9578qj9cch5ww0sttg9pym8ar6arlyc9re acoin1ghcvvnwfqtqqhxtf97jn87ran4lshwdum5e3m9 1000000000000uacoin --fees 1000000uacoin --keyring-backend test --chain-id acoin-1  -y

bcoind tx bank send bcoin1dq63aa4r95cc4za7wrsfzxr0w377rx2az25cwd bcoin1q4wz4lx06kh2fujlr0gmkm034u70eyhfv99nrk 1000000000000ubcoin --fees 1000000ubcoin --keyring-backend test --chain-id bcoin-1  -y


Check balance 
natancoind query bank balances $(natancoind keys show alice -a --keyring-backend test)
natancoind query bank balances $(natancoind keys show relayer -a --keyring-backend test)
cyntiacoind query bank balances $(cyntiacoind keys show Alice -a --keyring-backend test)
cyntiacoind query bank balances $(cyntiacoind keys show relayer -a --keyring-backend test)


hermes query clients —host-chain acoin-1
hermes query clients --host-chain bcoin-1
hermes query connections —chain acoin-1
hermes query connections --chain bcoin-1

Hermes start

hermes create channel --a-chain acoin-1 --b-chain bcoin-1 --a-port transfer --b-port transfer --new-client-connection

If error, ps aux | grep hermes then kill -9 <PID>
Then hermes start and create channel again

hermes create channel \
  --a-chain natancoin-1 \
  --a-connection connection-0 \
  --a-port transfer \
  --b-port transfer


Inspect channel on each chain

acoind query ibc channel channels --output json
bcoind query ibc channel channels --output json

Transfer command 

acoind tx ibc-transfer transfer transfer channel-0 bcoin1dq63aa4r95cc4za7wrsfzxr0w377rx2az25cwd 1000000000uacoin --from acoin17jhj9578qj9cch5ww0sttg9pym8ar6arlyc9re --chain-id acoin-1 --keyring-backend test --gas auto --fees 10000000uacoin -y

bcoind tx ibc-transfer transfer transfer channel-0 acoin17jhj9578qj9cch5ww0sttg9pym8ar6arlyc9re 1000000000ubcoin --from bcoin1dq63aa4r95cc4za7wrsfzxr0w377rx2az25cwd --chain-id bcoin-1 --keyring-backend test --gas auto --fees 10000000ubcoin -y


Transfer dari natancoin ke cyntiacoin

 Prev balance
natancoin14eztkklkglmgvqpu0uhycxmyzve99x66dpeqrv : 1889600000000
cyntiacoin1lthd50p2cnsn7nptc42msjmhfs8geecvfm26e2 : 1890600000000


natancoind tx ibc-transfer transfer transfer channel-0 \
  cyntiacoin1lthd50p2cnsn7nptc42msjmhfs8geecvfm26e2 1000000000unatancoin \
  --from natancoin14eztkklkglmgvqpu0uhycxmyzve99x66dpeqrv \
  --chain-id natancoin-1 \
  --keyring-backend test \
  --gas auto --fees 4000000000unatancoin -y

 After balance
natancoin14eztkklkglmgvqpu0uhycxmyzve99x66dpeqrv : 1889600000000 -> 1884600000000 (-5000 natancoin)
cyntiacoin1lthd50p2cnsn7nptc42msjmhfs8geecvfm26e2 : 
balances:
- amount: "1000000000"
  denom: ibc/797EE030E206CBD3077E1E37B9D052C54624A9EF72C1188B998FB37202FCC67F
- amount: "1890600000000"
  denom: ucyntiacoin
pagination:
  total: "2"

cyntiacoind tx ibc-transfer transfer transfer channel-0 \
  natancoin14eztkklkglmgvqpu0uhycxmyzve99x66dpeqrv 1000000000ucyntiacoin \
  --from cyntiacoin1lthd50p2cnsn7nptc42msjmhfs8geecvfm26e2 \
  --chain-id cyntiacoin-1 \
  --keyring-backend test \
  --gas auto --fees 4000000000ucyntiacoin -y


After balance
natancoin14eztkklkglmgvqpu0uhycxmyzve99x66dpeqrv : 1884600000000 -> 1885600000000 (+1000 natancoin)
cyntiacoin1lthd50p2cnsn7nptc42msjmhfs8geecvfm26e2 : 1886600000000 (unatancoin empty & - 4000 cyntiacoin for fee)


Add new full node after chain running

# Copy binary to new node

# Initialize
.\acoind.exe init node3 --chain-id acoin-1

# Copy genesis.json from other node to ~/.coinname/config/genesis.json

# Set peers in config.toml
persistent_peers = "id1@ip1:26656,id2@ip2:26656"

# Edit app.toml
Set minimum-gas-prices = “5uacoin”

[api]
enable = true
swagger = true
address = "tcp://0.0.0.0:1319”

[grpc]
address = "localhost:9093”

# Edit config.toml

[rpc]
laddr = "tcp://0.0.0.0:26661”
pprof_laddr = "localhost:6063”

[p2p]
laddr = "tcp://0.0.0.0:26660”

# Edit client.toml
 node = "tcp://localhost:26661"

New-NetFirewallRule -DisplayName "Allow Tendermint 26656" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 26656
New-NetFirewallRule -DisplayName "Allow RPC 26657" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 26657


# Start
.\acoind.exe start


Adding a New Validator

# Join as a full node

# Create a wallet (keypair):
	.\acoind.exe keys add node3 --keyring-backend test

# Fund the wallet with native tokens (from existing validators, faucet, or exchange if listed).
 acoind tx bank send {from} {to} 100000000000uacoin --fees 1000000uacoin --keyring-backend test --chain-id acoin-1 -y
 acoind tx bank send acoin133rc32vyurw3fnjvsxrn75serse7jlg3j64kem acoin1s9j022kpuq02hd2d6l2k3ts4srs3tcccwm7wva 100000000000uacoin --fees 1000000uacoin --keyring-backend test --chain-id acoin-1 -y

# .\acoind.exe query bank balances $(acoind keys show node3 -a)

# Create validator transaction:
.\acoind.exe tendermint show-validator

Create validator.json : 
{
  "pubkey": {
    "@type": "/cosmos.crypto.ed25519.PubKey",
    "key": "oWg2ISpLF405Jcm2vXV+2v4fnjodh6aafuIdeoW+rUw="
  },
  "amount": "1000000000uacoin",
  "moniker": "node3",
  "identity": "",
  "website": "",
  "security": "",
  "details": "",
  "commission-rate": "0.10",
  "commission-max-rate": "0.20",
  "commission-max-change-rate": "0.01",
  "min-self-delegation": "1"
}

.\acoind.exe tx staking create-validator .\validator.json --chain-id acoin-1 --from node3 --keyring-backend test --gas auto --gas-adjustment 1.5 --fees 1500000uacoin -y

# If the transaction succeeds → this node is now a validator!
# It will show up in acoind query staking validators
