<h3>🛠 Manual installation</h3>

<h4>Updating packages and installing dependencies</h4>
<code><pre>sudo apt update && sudo apt upgrade -y
sudo apt install curl tar wget clang pkg-config libssl-dev jq build-essential git make ncdu -y</pre></code>

<h4>Environment variables</h4>
To set environment variables replace your wallet and moniker < YOUR_WALLET_NAME> < YOUR_MONIKER> without <> , and save and import the variables into the system.

<pre>
$MONIKER="NOIS_MONIKER"
$CHAIN_ID="nois-testnet-004"
</pre>

<h4>Install go</h4>
<pre>cd $HOME
VER="1.19.1"
wget "https://golang.org/dl/go$VER.linux-amd64.tar.gz"
sudo tar -C /usr/local -xzf "go$VER.linux-amd64.tar.gz"
rm -rf  "go$VER.linux-amd64.tar.gz"
echo "export PATH=$PATH:/usr/local/go/bin:$HOME/go/bin" >> $HOME/.bash_profile
source $HOME/.bash_profile
go version</pre>

<h4>Download and compile binaries</h4>
<pre>cd $HOME
rm -rf noisd 
git clone https://github.com/noislabs/noisd.git 
cd noisd 
git checkout v0.6.0 
make install</pre>


<h4>Configure and start the application</h4>
<pre>noisd config chain-id nois-testnet-004
noisd init NOIS_MONIKER --chain-id nois-testnet-004</pre>

<h4>Download genesis</h4>
<pre>wget -q -O $HOME/.noisd/config/genesis.json https://github.com/noislabs/networks/raw/main/nois-testnet-004/genesis.json</pre>

<h4>Set seeds and peers</h4>


<pre>SEEDS="72cd4222818d25da5206092c3efc2c0dd0ec34fe@161.97.96.91:36656"
PEERS="5ecd40831e453845587cbd03534e68a7b9fc3576@nois-testnet-peer.itrocket.net:21656,0154634ac7c81382fb2dc4017d1127a8ed0c0aec@65.108.254.238:26656,7bf392b33faa03a68c83c933623c84cdfbcb5a0e@178.63.8.245:60656,8aa378cf04c5eb13943c765c9b8f63b5f263b7e9@89.116.27.24:26956"
sed -i 's|^seeds *=.*|seeds = "'$SEEDS'"|; s|^persistent_peers *=.*|persistent_peers = "'$PEERS'"|' $HOME/.noisd/config/config.toml
</pre>

<p>You can find more peers here:
<a href="[https://cumulo.pro/en/nois/peers.php](view-source:https://cumulo.pro/en/nois/peers.php)">https://cumulo.pro/en/nois/peers.php</a></p>

<h4>Configure pruning</h4>
<pre>
PRUNING="custom"
PRUNING_KEEP_RECENT="100"
PRUNING_INTERVAL="41"
 
sed -i -e "s/^pruning *=.*/pruning = \"$PRUNING\"/" $HOME/.noisd/config/app.toml
sed -i -e "s/^pruning-keep-recent *=.*/pruning-keep-recent = \
\"$PRUNING_KEEP_RECENT\"/" $HOME/.noisd/config/app.toml
sed -i -e "s/^pruning-interval *=.*/pruning-interval = \
\"$PRUNING_INTERVAL\"/" $HOME/.noisd/config/app.toml</pre>

<h4>Set the minimum gas price</h4>
<pre>sed -i -e "s/^minimum-gas-prices *=.*/minimum-gas-prices = \"0unois\"/" $HOME/.noisd/config/app.toml

sed -i -e "s/^indexer *=.*/indexer = \"null\"/" $HOME/.noisd/config/config.toml</pre>

<h4>Activate prometheus<h4>
<pre>sed -i -e "s/prometheus = false/prometheus = true/" $HOME/.noisd/config/config.toml</pre>

<h4>Clean up old data<h4>
<pre>noisd tendermint unsafe-reset-all --home $HOME/.noisd --keep-addr-book</pre>

 
<h3>♻️ Fast synchronisation with snapshot (Optional)</h3>
<p>You can sync your Nois Network node quickly by downloading a recent snapshot:</p>

<pre>
SNAP_NAME=$(curl -s https://snapshots1-testnet.nodejumper.io/nois-testnet/info.json | jq -r .fileName)
curl "https://snapshots1-testnet.nodejumper.io/nois-testnet/${SNAP_NAME}" | lz4 -dc - | tar -xf - -C "$HOME/.noisd"

   </pre>

<h3>🛎 Service with SystemD</h3>
Create the service file
<pre>
sudo tee /etc/systemd/system/noisd.service > /dev/null << EOF
<a name="monitoring" id="monitoring"></a>[Unit]
Description=noisd Nois Network daemon
After=network-online.target
[Service]
User=$USER
ExecStart=$(which noisd) start
Restart=on-failure
RestartSec=3
LimitNOFILE=4096
[Install]
WantedBy=multi-user.target
EOF
</pre>
 
<h4>Enable, start service and check logs</h4>
<pre>
sudo systemctl daemon-reload
sudo systemctl enable noisd 
sudo systemctl restart noisd 
sudo journalctl -u noisd -f</pre>

<h3>🗝Wallet</h3>

<h4>Create wallet</h4>
<p>Don’t forget to save the mnemonic.</p>

<pre>noisd keys add $NOIS_WALLET</pre>

<h4>Restore wallet</h4>
<pre>noisd keys add $noisd --recover</pre>

<h4>Deposit funds into your wallet</h4>
<p>Before creating a validator, you have to deposit funds in your wallet, go to the Nois discord server and request them in the faucet channel.</p>

<pre>$request <address wallet></pre>

<h3>📝Validator</h3>

<h4>Save the wallet and validator address</h4>
<pre>NOIS_WALLET=$(noisd keys show $noisd -a)
NOIS_VALOPER_ADDRESS=$(noisd keys show $noisd --bech val -a)
echo "export noisd_ADDRESS="${noisd_ADDRESS} >> $HOME/.bash_profile
echo "export NOIS_VALOPER_ADDRESS="${NOIS_VALOPER_ADDRESS} >> $HOME/.bash_profile
source $HOME/.bash_profile</pre>


<h4>Create Nois Network validator</h4>
<p>Before creating a validator, you should make sure that the node is synchronised and check the balance of your wallet.</p>

<h5>Check synchronisation status</h5>
<p>Once your node is fully synchronised, the output will read false.</p>

<pre>noisd status 2>&1 | jq .SyncInfo</pre>

<h5>Check your balance</h5>
<pre>noisd query bank balances $noisd_ADDRESS</pre>

<h5>Create validator</h5>
<pre>noisd tx staking create-validator \
  --amount 1900000unois \
  --from $NOIS_WALLET \
  --commission-max-change-rate "0.01" \
  --commission-max-rate "0.2" \
  --commission-rate "0.05" \
  --min-self-delegation "1" \
  --pubkey  $(noisd tendermint show-validator) \
  --moniker NOIS_MONIKER \
  --chain-id $noisd \
  --gas auto \
  --gas-adjustment 1.3 \
  --fees=2000unois</pre>

<p>You can add the flags — website — security-contact — identity — details (optional)</p>

<pre>--website <WEB_SITE_URL> \
--security-contact <YOUR_CONTACT> \
--identity <KEYBASE_IDENTITY> \
--details <YOUR_VALIDATOR_DETAILS></pre>

<h3>🎛 Monitoring</h3>
<p>If you want to set up a monitoring and alerting system use our guide to monitoring Cosmos nodes with tenderduty.</p>

<h3>🛎 SystemD commands</h3>
<h4>Stop the service</h4>
<pre>sudo systemctl stop noisd</pre>
<h4>Start service</h4>
<pre>sudo systemctl start noisd</pre>
<h4>Restart service</h4>
<pre>sudo systemctl restart noisd</pre>
<h4>Check logs</h4>
<pre>sudo journalctl -u noisd -f</pre>
<h4>Check status</h4>
<pre>sudo systemctl status noisd</pre>

<h3>📈 Node information</h3>
<h4>Synchronization information</h4>
<pre>noisd status 2>&1 | jq .SyncInfo</pre>
<h4>Node information</h4>
<pre>noisd status 2>&1 | jq .NodeInfo</pre>
<h4>Validator information</h4>
<pre>noisd status 2>&1 | jq .ValidatorInfo</pre>
<h4>Get peers</h4>
<pre>echo $(noisd tendermint show-node-id)'@'$(curl -s ifconfig.me)':'$(cat $HOME/.noisd/config/config.toml | sed -n '/Address to listen for incoming connection/{n;p;}' | sed 's/.*://; s/".*//')</pre>

<h3>🔏 Wallet operation</h3>
<h4>Check balance</h4>
<pre>noisd query bank balances $NOIS_WALLET_ADDRESS</pre>
<h4>Wallet Key List</h4>
<pre>noisd keys list</pre>
<h4>Create a new wallet</h4>
<pre>noisd keys add $NOIS_WALLET</pre>
<h4>Wallet recovering</h4>
<pre>noisd keys add $NOIS_WALLET --recover</pre>
<h4>Delete wallet</h4>
<pre>noisd keys delete $NOIS_WALLET</pre>
<h4>Transfer funds</h4>
<pre>noisd tx bank send $NOIS_WALLET_ADDRESS <ANOTHER_NOIS_WALLET_ADDRESS> 800000000unois --gas auto --gas-adjustment 1.3</pre>

<h3>💬 Governance</h3>
<h4>List all proposals</h4>
<pre>noisd query gov proposals</pre>
<h4>Vote YES</h4>
<pre>noisd tx gov vote 1 yes --from $NOIS_WALLET --chain-id $NOIS_CHAIN_ID --gas-adjustment 1.4 --gas auto -y</pre>
<h4>Vote NO</h4>
<pre>noisd tx gov vote 1 no --from $NOIS_WALLET --chain-id $NOIS_CHAIN_ID --gas-adjustment 1.4 --gas auto -y</pre>
<h4>Refrain</h4>
<pre>noisd tx gov vote 1 abstain --from $NOIS_WALLET --chain-id $NOIS_CHAIN_ID --gas-adjustment 1.4 --gas auto -y</pre>

<h3>🚰 Staking, delegation and rewards</h3>
<h4>Withdraw all rewards</h4>
<pre>noisd tx distribution withdraw-all-rewards --from $NOIS_WALLET --chain-id $NOIS_CHAIN_ID --gas auto --gas-adjustment 1.3</pre>
<h4>Withdraw commission</h4>
<pre>noisd tx distribution withdraw-rewards $NOIS_VALOPER_ADDRESS --from $NOIS_WALLET --commission --fees 10001unois</pre>
<h4>Delegate Stake</h4>
<pre>noisd tx staking delegate $NOIS_VALOPER_ADDRESS 250000000unois --from $NOIS_WALLET --chain-id $NOIS_CHAIN_ID --gas=auto --gas-adjustment 1.3</pre>

<h3>✔️ Validator operation</h3>
<h4>Edit validator</h4>
<pre>noisd tx staking edit-validator \
  --moniker=$NODENAME \
  --identity=<keybase_id> \
  --website="<website>" \
  --details="<validator_description>" \
  --chain-id=$NOIS_CHAIN_ID \
  --from=$NOIS_WALLET  --fees=1250unois</pre>
  
<h3>Validator information</h3>
<pre>noisd status 2>&1 | jq .ValidatorInfo</pre>
<h4>Jailing information</h4>
<pre>noisd q slashing signing-info $(noisd tendermint show-validator)</pre>
<h4>Validator unjailing</h4>
<pre>noisd tx slashing unjail --broadcast-mode=block --from $NOIS_WALLET --chain-id $NOIS_CHAIN_ID --gas auto --gas-adjustment 1.5</pre>
 
<h3>🗑 Delete node</h3>
<pre>sudo systemctl stop noisdsudo systemctl disable noisdsudo rm -rf /etc/systemd/system/noisd*
sudo systemctl daemon-reload
sudo rm $(which noisd)
sudo rm -rf $HOME/.noisdsudo rm -fr $HOME/noisdsed -i "/NOIS_/d" $HOME/.bash_profile</pre>
