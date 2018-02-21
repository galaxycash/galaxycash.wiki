You need static(white) ip(v4), and open port for MN in firewall for incoming connections.
Guide created in testnet, GalaxyCash addresses first Symbol is 'H', in mainnet 'G'

1) ### Open your wallet, go to console and type:
>             getaccountaddress MN
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/gennewaddress.png)

2) ### After you get your address type:
>             masternode genkey
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/genkey.png)

3) ### Send exactly 5000 GCH to address generated in the first step (OBS: DON'T use AnonSend)
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/sendto0.png)

4) ### Wait for 13 confirmations

5) ### Go back on the console and type:
>             masternode outputs
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/outputs0.png)

6) ### Save the output content got on STEP 5, close your wallet, open the file galaxycash.conf located in GalaxyCash data folder

7) ### Open the file galaxycash.conf located in GalaxyCash data folder and add the following lines:
>             masternode=1
>             masternodeaddr=YOUR_DEDICATED_IP:7604
>             masternodeprivkey=THE KEY WHAT YOU GOT ON STEP 2
>             externalip=YOUR_DEDICATED_IP
>             nlogtimestamps=1
>             txindex=1
>             mnconflock=1
>             stake=0
>             staking=0
>             discover=0
>             server=0
>             listen=1
>             addnode=195.133.201.213:7604
>             addnode=195.133.201.213:7688
>             addnode=37.144.147.109:7604
>             addnode=35.224.227.214:7604
>             addnode=35.199.170.116:7604
>             addnode=45.77.144.49:7604
>             addnode=35.229.115.102:7604
>             addnode=45.117.82.106:7604

8) ### Create a file called masternode.conf in the GalaxyCash data folder and add the following parameters:
*           MN_ALIAS DEDICATEDIP:7604 MASTERNODE_PRIVKEY TRANSACTION_HASH INDEX

>             MN_ALIAS = Name defined on the first step (on the tutorial is MN1) 
>             DEDICATEDIP = Your dedicated external IP 
>             MASTERNODE_PRIVKEY = The private key got on STEP 2 
>             TRANSACTION_HASH = First data returned after typed the command on STEP 5 
>             INDEX = Second data returned after typed the command on STEP 5

>             MN 127.0.0.1:17604 35SP1bE9qHGmpD8KKHgKrAmLtVwAbKAwRUzAXaYdAXf2MkVvLpo ea096143b77988684a55068acf6a3eb269fee1ebc9ec81002bd72af430000dba 1

9) ### Open your wallet and wait for network shows that your new masternode is active! (you can wait few minutes and use the command masternode status on console to check)

### For check masternode status, open debug console and enter masternode start