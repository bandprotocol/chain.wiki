**IMPORTANT:** Please make sure your node meet the requirement of RAM **16GB**

This document describes a procedure to upgrade Bandchain from GuanYu to Laozi. We will proceed with these steps together at the following time and date


- Halt time is Thursday, September 23, 2021 9:00:00 AM UTC


**NOTE**: Before the migration date, please add `--halt-time` flag in your `bandd` service and restart the service, so that at the specified time, `bandd` will stop automatically.
```bash
bandd start --halt-time 1632387600
```

## Step 0: Setup Environment

```bash!
# GuanYu's halted block will be announced when the network reaches the halt time
export HALTED_BLOCK=9429295
# Laozi's genesis date
export GENESIS_DATE=2021-09-23T12:00:00Z
# validator's wallet name for export key and activate oracle
export WALLET_NAME=<YOUR_WALLET>
# Laozi's new node name for showing on the network
export MONIKER=<YOUR_MONIKER>
# CHAIN ID
export CHAIN_ID_LAOZI=laozi-mainnet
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
bandd version --long | head -7

# name: bandchain
# server_name: bandd
# client_name: bandcli
# version: 1.3.0
# commit: deefc4d7ca6f90ded6a64d2ffedf7853cf5c6e42
# build_tags: ledger
# go: go version go1.14.15 linux/amd64
```

### Step 1.3: Export genesis file & wallet

The following information will be included in the genesis file. This might takes a long time (around 2 hours based on IOPS of disk).

**WARNING:** You might want to use [tmux](https://www.hamvocke.com/blog/a-quick-and-easy-guide-to-tmux/), since this process is long and your ssh connection may be disconnected in the middle.

```bash=
cd $HOME
bandd export --for-zero-height --height $HALTED_BLOCK > guanyu_mainnet_genesis.json
```

### Step 1.4: Verify integrity of genesis file.

The expected hash of the genesis file will be announced on Band Protocol's [discord server](https://100x.band/discord) under `#validators` channel).

In order to preserve the consistency of generating the hash, all fields in JSON content should be sorted. This can be done by using `jq` command. Then, pipe the output to `shasum` to produce hash.

```bash=
sudo apt-get update
sudo apt-get install -y build-essential jq
jq -S -c -M '' guanyu_mainnet_genesis.json | shasum -a 256
# def4a5d063ea41a05e776b16dba7f8f4cce3ff5c29a2ce3e93a27110835e1fa7  -
```

We will announce a SHA256 hash to be compared with your hash, so, **Please compare them before further steps**.

### Step 1.5: Export wallet (Can skip if using ledger hardware wallet)

If there are wallets on validator nodes (keys in keyring type `os`), they should be exported by the following command.


```bash=
bandcli keys export $WALLET_NAME
```

After running the command, it will ask to input the password to encrypt the private key. Then, a private key will be displayed on terminal, similar to the example below.

```bash
# 
# -----BEGIN TENDERMINT PRIVATE KEY-----
#
# ...
# -----END TENDERMINT PRIVATE KEY-----
# 
```

### Step 1.6: Install Laozi version of bandd (v2.3.0).

After the genesis file of GuanYu is exported, a new version of bandd **v2.3.0** will be used to begin initializing and run the new Laozi node. This can be done by executing the following commands.

```bash=
# Remove old version of go (1.14)
rm -r $HOME/go/bin
sudo rm -r /usr/local/go

# Install new version of go (1.16)
wget https://dl.google.com/go/go1.16.7.linux-amd64.tar.gz
sudo tar -C /usr/local -xzf go1.16.7.linux-amd64.tar.gz
echo "export PATH=\$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.profile
source $HOME/.profile

# Clone Laozi code from the new repository and build bandd and yoda
git clone https://github.com/bandprotocol/chain.git
cd chain
git checkout v2.3.0
make install
```

Make sure that `bandd` version is the latest Laozi version.

```bash=
bandd version --long | head -6

# name: bandchain
# server_name: bandd
# version: 2.3.0
# commit: 4fe19638b33043eed4dec9861cda40962fb5b2a7
# build_tags: ledger
# go: go version go1.16.7 linux/amd64
```

### Step 1.7: Migrate the exported genesis file to be compatible with Laozi Bandchain

Since GuanYu Bandchain uses Cosmos SDK v0.39 while Laozi Bandchain uses Cosmos SDK v0.44, Migrating the genesis file is required for compatibility.

After migrated the genesis file, please make sure that SHA256 hash of the file is valid.

```bash=
# Migrate GuanYu's genesis file to be compatible with Laozi version
cd $HOME
bandd migrate guanyu_mainnet_genesis.json --chain-id=$CHAIN_ID_LAOZI --genesis-time=$GENESIS_DATE > laozi_mainnet_genesis.json

# Check integrity
jq -S -c -M '' laozi_mainnet_genesis.json | shasum -a 256
# 4a3ec61c4db646da568ef5676dbaa597d58af9e6b8774aacc207b02a2fa930df -
```

We will announce a SHA256 hash to be compared with your hash, so, **Please compare them before further steps**.

### Step 1.8: Initialize Laozi Bandchain node

Initialize Laozi BandChain node and copy configuration files from GuanYu folder `.bandd` to Laozi folder `.band`.

```bash=
bandd init $MONIKER --chain-id $CHAIN_ID_LAOZI
cp $HOME/.bandd/config/priv_validator_key.json $HOME/.band/config
cp $HOME/.bandd/config/node_key.json $HOME/.band/config
cp -r $HOME/.bandd/files $HOME/.band

mv laozi_mainnet_genesis.json $HOME/.band/config/genesis.json
```

### Step 1.9: Update seeds or persistence peers of your node to the new network.

This can be done by editing `seeds` or `persistent_peers`  property in `$HOME/.band/config/config.toml`.

We will share a list of seeds and persistence peers on the #validators discord channel in migration day.

### Step 1.10: Import wallet key from exported GuanYu key (From step 1.5)

Import the exported key that we saved in a file from step 1.5. When importing the key, it will ask for a password to decrypt the key.

```bash=
# Only import if you have exported key
bandd keys import $WALLET_NAME $HOME/${WALLET_NAME}_privkey.txt

# Please make sure that the key has been imported successfully
bandd keys list

# If key has been import successfully, then delete the file
rm $HOME/${WALLET_NAME}_privkey.txt
```

After imported the key. Make sure that the key has been imported successfully by running the command `bandd keys list`.

**Note**: If those above commands didn't work, you can recover your wallet key by  using your **mnemonic phrase** instead.

```
bandd keys add ${WALLET_NAME} --recover
```

### Step 1.11: Finally, start Laozi Bandchain

**Note**: Don't forget to remove `halt-time` flag from your `bandd.service` file and then start `bandd` service by this command.

```bash=
# MAKE SURE YOU HAVE REMOVED `--halt-time`
sudo systemctl start bandd
```

After started, log output can be viewed with `journalctl -u bandd.service -f`. If genesis time is future, the node will wait until reach the genesis time to start the first block. Log should be displayed similar to the following log

```
... INF Starting Node service impl=Node
... INF Genesis time is in the future. Sleeping until then... genTime=2021-09-23T12:00:00Z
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

### Step 2.3: Update Yoda Executor (v2.3.0)

**IMPORTANT**: There is an update in executor configuration. You can **set up a new executor** by using the instructions on following pages (select either one of these methods):

- [AWS Lambda Function Setup](https://github.com/bandprotocol/data-source-runtime/wiki/Setup-Yoda-Runtime-Using-AWS-Lambda)
- [Google Cloud Function Setup](https://github.com/bandprotocol/data-source-runtime/wiki/Setup-Yoda-Runtime-Using-Google-Cloud-Function)

On the other hand, you can **update the executor** with the latest configuration:
- [AWS Lambda Function Update](https://github.com/bandprotocol/data-source-runtime/wiki/Update-Yoda-Executor-on-AWS-Lambda)
- [Google Cloud Function Update](https://github.com/bandprotocol/data-source-runtime/wiki/Update-Yoda-Executor-on-Google-Cloud-Function)

**Note**: This upgrade executor is backward compatible, so you can use this version on all BandChain networks.


### Step 2.4: Start Yoda service
**Note**: Please wait for the chain to start mining the block first to do the following instructions.

```
sudo systemctl restart yoda
```

type `journalctl -u bandd.service -u yoda.service -f` to view both logs in the same console.

### Step 2.5: Send MsgActivate to reactivate yourself as an oracle provider
```bash=
bandd tx oracle activate \
    --from $WALLET_NAME \
    --chain-id $CHAIN_ID_LAOZI
```

Now, block explorer can be accessed [here](https://cosmoscan.io) to check your validator status.



And that is all about upgrading BandChain node to the new era.

## Appendix A: Recovery Procedures

In case we need to roll back to GuanYu mainnet, please follow these steps.

### Step 0: Setup Environment
```bash!
export CHAIN_ID_GUANYU=band-guanyu-mainnet

export PERSISTENT_PEERS_GUANYU="68984b341fbf9809a991c72cfe32fbc87553583c@35.198.219.75:26656,ba227966e96506acd5d0110af3a2d4462d96ad31@34.86.22.219:26656,8a9ef0d45c84a5f0f97764e6f9f7606cdd8e9ff8@35.198.224.241:26656,71341cc638a0a72e72b0409b04a5d02c01057336@34.64.236.244:26656,90f3cf88314a212d1c819c58fd09ff0ccba733cd@104.155.54.168:26656,7915e2215268e9c0028218132e22fffc09e3e265@35.190.145.167:26656"
```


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
