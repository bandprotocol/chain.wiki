This document describes a procedure to upgrade Bandchain from GuanYu mainnet to Laozi mainnet. We will proceed these steps together at following block and date

```env
HALTED_BLOCK=7486289
# UTC Timezone
LAOZI_GENESIS_DATE=2021-07-13T17:02:01.497670023Z

```

## Step 0: Setup Environment

```bash!
# GuanYu's halted block
export HALTED_BLOCK=7486289
# Laozi's genesis date
export GENESIS_DATE=2021-07-13T17:02:01.497670023Z
# validator's wallet name
export WALLET_NAME=<YOUR_WALLET>
# Laozi's new node name
export MONIKER=<YOUR_MONIKER>

# CHAIN ID
export CHAIN_ID_LAOZI=band-laozi-mainnet
export CHAIN_ID_GUANYU=band-guanyu-mainnet

export PERSISTENT_PEERS_LAOZI="a370cf1b0b935eaec81921d5cf5e7101c9a36b91@34.87.127.167:26656,21d76f35eca69dbc9f956b6f753cbe150b057b9f@35.199.51.105:26656,b1fd0195122e493c9f8087b5070b7a1aca2b83bc@35.240.206.85:26656,23003f861d23fdc3b7203842f629792083d68721@34.64.113.1:26656,abe92d2525cd32bdc071045bea899b662e444c2d@34.79.225.196:26656,51bf6ec21a77008793743759834d2f413ec34aeb@34.139.33.210:26656,002a452b3d083e82908dd31ba8a5c3539cf33467@13.212.102.24:26656,375081e5e29f96d1832c10c83761d5fb99895500@44.192.24.195:26656,fea21c257d791b65f71bfbf42a37a0029fcf5ccf@204.236.187.233:26656,3e3511d53247c32036985b56d4af3b621e1d3740@13.52.105.253:26656,4313599f068d321957800af0851412a55bb92f73@3.37.82.201:26656,227a2a070a90e5e5ea396dc19bb81bccd2e71715@204.236.165.140:26656,82a496102730f15523db2963b94edefe5dfbacec@54.251.218.99:26656,96123b3440f99394f4fbe91eccc5fde455e41476@121.78.247.251:41656,d047cfabdfd5e244af530d6d2101d07c45ff7424@165.22.167.234:41656,48f26a2c8d238b01124d49818c3bddba826c4356@136.243.5.247:58856,2f62588be3cf41a019289097c2068c4e65aa5e37@95.217.213.135:26656,c1b93580023f12891683431e25fb05d6e4372bef@188.34.207.243:26656,1a4af7cbd3db94a3881dc35cfa261ec2ac788f8f@91.246.64.247:26656,58ce8a2bd441057c0b18d0812f692b2d8af55af7@168.119.61.205:26656,49ceacef5d64acfa342f3457dbc7808dc33390cd@51.222.80.128:26656,7b6c00012f2411cbfc6f6ecde728d630325edd55@136.243.5.13:26656"
export PERSISTENT_PEERS_GUANYU="924a8094846222e14c7b86bfb42c0ddfd93cc6d1@gyms1.bandchain.org:26656,4c0b2cadc5ec7de90379b4a8fb7e19c252c7e565@gyms2.bandchain.org:26656"
```

## Step 1: Migrate Validator Node

### Step 1.1: Stop current node by running the command below

```bash=
sudo systemctl stop bandd.service
sudo systemctl stop yoda.service
```

### Step 1.2: Upgrade GuanYu node to the latest version

Since there is latest patch that improve method of exporting genesis file, the latest version of GuanYu Bandchain is required.

```bash=
cd $HOME/bandchain/chain
git checkout master
git pull
git checkout v1.3.0
make install
```

Please make sure that `bandd` and `bandcli` is now the latest version.

```bash=
bandd version --long

# name: bandchain
# server_name: bandd
# client_name: bandcli
# version: 1.3.0
# commit: deefc4d7ca6f90ded6a64d2ffedf7853cf5c6e42
# build_tags: ledger
# go: go version go1.14.15 linux/amd64
```

### Step 1.3: Export genesis file & wallet

The following information will be included in the genesis file. This might takes a long time (around 2 hours).

**WARNING:** You might want to use [tmux](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/), since this process is long and your ssh connection may be disconnected in the middle.

```bash=
cd $HOME
bandd export --for-zero-height --height $HALTED_BLOCK > guanyu_mainnet_genesis.json
```

If there are wallets on validator nodes (keys in keyring type `os`), they should be exported by the following command.

**Note that if Ledger hardware wallet is used to store keys, following exporting keys steps may be skipped.**

```bash=
bandcli keys export $WALLET_NAME
```

After running the command, it will ask to input the password to encrypt the private key. Then, a private key will be displayed on terminal, similar to the example below.

```bash
# 
# -----BEGIN TENDERMINT PRIVATE KEY-----

# ...
# -----END TENDERMINT PRIVATE KEY-----
# 
```

Copy the result similar to the above and save it to a file temporarily.

```bash=
vim $HOME/${WALLET_NAME}_privkey.txt
```

### Step 1.4: Verify integrity of genesis file.

The expected hash of the genesis file will be announced on Band Protocol's [discord server](https://100x.band/discord) under `#validators` channel).

In order to preserve the consistency of generating the hash, all fields in JSON content should be sorted. This can be done by using `jq` command. Then, pipe the output to `shasum` to produce hash.

```bash=
sudo apt-get update
sudo apt-get install -y build-essential jq
jq -S -c -M '' guanyu_mainnet_genesis.json | shasum -a 256
# 0ca968f0e1dedc8035e6d798fea14e1a018cb61290685d470b02b4f0681fbcb4  -
```

We will announce a SHA256 hash to be compared with your hash, so, **Please compare them before further steps**.

### Step 1.5: Install Laozi version of bandd (v2.0.3).

After the genesis file of GuanYu is exported, a new version of bandd **v2.0.3** will be used to begin initializing and run the new Laozi node. This can be done by executing the following commands.

```bash=
# Remove old version of go (1.14)
rm -r $HOME/go/bin
sudo rm -r /usr/local/go

# Install new version of go (1.15)
wget https://dl.google.com/go/go1.15.13.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.15.13.linux-amd64.tar.gz
echo "export PATH=\$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.profile
source $HOME/.profile

# Clone Laozi code from the new repository and build bandd and yoda
git clone https://github.com/bandprotocol/chain.git
cd chain
git checkout v2.0.3
make install
```

Make sure that `bandd` version is the latest Laozi version.

```bash=
bandd version --long


# name: bandchain
# server_name: bandd
# version: 2.0.3
# commit: 0c07fe24fdb6b5183a6f79f2fbf2808f3afd53e8
# build_tags: ledger
# go: go version go1.15.13 linux/amd64
```

### Step 1.6: Migrate the exported genesis file to be compatible with Laozi Bandchain

Since GuanYu Bandchain uses Cosmos SDK v0.39 while Laozi Bandchain uses Cosmos SDK v0.42, Migrating the genesis file is required for compatibility.

After migrated the genesis file, please make sure that SHA256 hash of the file is valid.

```bash=
# Migrate GuanYu's genesis file to be compatible with Laozi version
cd $HOME
bandd migrate guanyu_mainnet_genesis.json --chain-id=$CHAIN_ID_LAOZI --genesis-time=$GENESIS_DATE > laozi_mainnet_genesis.json

# Check integrity
jq -S -c -M '' laozi_mainnet_genesis.json | shasum -a 256
# 575c100b927f8647821a8ab4532354338ae6f1f4053fbd2fe58bf7cb53ebf6ad -
```

We will announce a SHA256 hash to be compared with your hash, so, **Please compare them before further steps**.

### Step 1.7: Initialize Laozi Bandchain node

Initialize Laozi BandChain node and copy configuration files from GuanYu folder `.bandd` to Laozi folder `.band`.

```bash=
bandd init $MONIKER --chain-id $CHAIN_ID_LAOZI
cp $HOME/.bandd/config/priv_validator_key.json $HOME/.band/config
cp $HOME/.bandd/config/node_key.json $HOME/.band/config
cp -r $HOME/.bandd/files $HOME/.band

mv laozi_mainnet_genesis.json $HOME/.band/config/genesis.json
```

Import the exported key that we saved in a file. When importing the key, it will ask for a password to decrypt the key.

```bash=
# Only import if you have exported key
bandd keys import $WALLET_NAME $HOME/${WALLET_NAME}_privkey.txt

# Please make sure that the key has been imported successfully
bandd keys list

# If key has been import successfully, then delete the file
rm $HOME/${WALLET_NAME}_privkey.txt
```

After imported the key. Make sure that the key has been imported successfully by running the command `bandd keys list`.

### Step 1.8: Update persistence peers of your node to BandChain peers.

This can be done by editing `persistent_peers` property in `$HOME/.band/config/config.toml`.

```bash=
sed -E -i \
  "s/persistent_peers = \".*\"/persistent_peers = \"$PERSISTENT_PEERS_LAOZI\"/" \
  $HOME/.band/config/config.toml
```

### Step 1.9: Finally, start Laozi Bandchain

```bash=
sudo systemctl start bandd
```

After started, log output can be viewed with `journalctl -u bandd.service -f`. If genesis time is future, the node will wait until reach the genesis time to start the first block. Log should be displayed similar to the following log

```
... INF Starting Node service impl=Node
... INF Genesis time is in the future. Sleeping until then... genTime=2021-07-13T17:00:00Z
```

If all goes well, the node daemon should have been started syncing after pass the agreed block time.

**Please wait for genesis block to begin, then resume the procedure.**

```
... INF starting ABCI with Tendermint
.
.
.
... INF committed state app_hash=... height=1 module=state num_txs=0
... INF indexed block height=1 module=txindex

```

## Step 2: Migrate Yoda

### Step 2.1: Migrate Yoda's keyring

The keyring folder of Yoda should be renamed to `keyring-test`.

```bash=
# PLEASE MAKE SURE THAT NO TRALING SLASH IN BOTH PATHS
mv $HOME/.yoda/keyring-test-band $HOME/.yoda/keyring-test
```

### Step 2.2: Update chain-id config on yoda

First let's config Yoda to use the new chain ID.

```bash=
yoda config chain-id $CHAIN_ID_LAOZI
```

### Step 2.3: Update Yoda Executor (v2.0.1)

Currently, the latest version for Executor is **v2.0.1**. Follow the instructions on the following pages (select either one of these methods) to update to a new version:

- [AWS Lambda Function](https://github.com/bandprotocol/data-source-runtime/wiki/Update-Yoda-Executor-on-AWS-Lambda)
- [Google Cloud Function](https://github.com/bandprotocol/data-source-runtime/wiki/Update-Yoda-Executor-on-Google-Cloud-Function)

### Step 2.4: Update service file (Recommended to prevent oracle status down in some rare cases)

**Noted**: Please wait for the chain to start mining the block first to do the following instructions.

1. Add this line into the last line of `[Unit]` section in `bandd.service` that make `yoda` will be started when `bandd` starting a new process.
```
Requires=yoda.service
```

**OR**

Use this command to update `bandd.service`
```bash=
# Write bandd service file to /etc/systemd/system/bandd.service
export USERNAME=$(whoami)
sudo -E bash -c 'cat << EOF > /etc/systemd/system/bandd.service
[Unit]
Description=BandChain Node Daemon
After=network-online.target
Requires=yoda.service

[Service]
User=$USERNAME
ExecStart=/home/$USERNAME/go/bin/bandd start
Restart=always
RestartSec=3
LimitNOFILE=4096

[Install]
WantedBy=multi-user.target
EOF'
```


2. Add this line at the last line of `[Unit]` section in `yoda.service` that makes `yoda` stop when `bandd` stops.
```
PartOf=bandd.service
```
and Add `ExecStartPre` on `[Service]` section waiting for `bandd` start syncing and can able to send data to `yoda`
```
ExecStartPre=/bin/sleep 10
```

**OR**

Use this command to update `yoda.service`
```bash=
# Write yoda service to /etc/systemd/system/yoda.service
export USERNAME=$(whoami)
sudo -E bash -c 'cat << EOF > /etc/systemd/system/yoda.service
[Unit]
Description=Yoda Daemon
After=network-online.target
PartOf=bandd.service

[Service]
User=$USERNAME
ExecStart=/home/$USERNAME/go/bin/yoda run
Restart=always
RestartSec=3
LimitNOFILE=4096
ExecStartPre=/bin/sleep 10

[Install]
WantedBy=multi-user.target
EOF'
```

3. After editing those files, then run these commands to restart the services.


```bash=
sudo systemctl daemon-reload
sudo systemctl restart bandd
```

type `journalctl -u bandd.service -u yoda.service -f` to view both logs in the same console.

### Step 2.5: Send MsgActivate to reactivate yourself as an oracle provider
```bash=
bandd tx oracle activate \
    --from $WALLET_NAME \
    --chain-id $CHAIN_ID_LAOZI
```

Now, block explorer can be accessed [here](https://cosmoscan.io) to check your validator status.

And that is all about upgrading BandChain node to the new era. Happy staking :).

## Appendix A: Recovery Procedures

In case we need to roll back to GuanYu mainnet, please follow these steps.


### Step 1: Stop current node by running the command below

```bash=
sudo systemctl stop bandd
sudo systemctl stop yoda
```

### Step 2: Revert `go` version to 1.14

```bash=
rm -r $HOME/go/bin
sudo rm -r /usr/local/go

# Install go
wget https://golang.org/dl/go1.14.15.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.14.15.linux-amd64.tar.gz

echo "export PATH=\$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.profile
source $HOME/.profile
```

### Step 3: Bring back `bandd` **v1.2.7a** and `yoda`

```bash=
cd bandchain/chain
git checkout v1.2.7a
make install

# PLEASE MAKE SURE THAT NO TRALING SLASH IN BOTH PATHS
mv $HOME/.yoda/keyring-test $HOME/.yoda/keyring-test-band
```

### Step 4: Update persistence peers of your node to BandChain peers.

```bash=
sed -E -i \
  "s/persistent_peers = \".*\"/persistent_peers = \"${PERSISTENT_PEERS_GUANYU}\"/" \
  $HOME/.bandd/config/config.toml
```

### Step 5: Restart bandd service

```bash=
sudo systemctl start bandd
```

Tail the log output with `journalctl -u bandd.service -f`. If all goes well, you should see that the node daemon has started syncing on GuanYu mainnet chain again.

```
... bandd: I[..] starting ABCI with Tendermint                module=main 
... bandd: I[..] Executed block                               module=state height=xx validTxs=0 invalidTxs=0
... bandd: I[..] Committed state                              module=state height=xx txs=0 appHash=...
...

```

### Step 6: Re-config & Start Yoda

Set Yoda chain ID to the old ID, then start it.

```bash=
yoda config chain-id $CHAIN_ID_GUANYU
sudo systemctl start yoda
```
