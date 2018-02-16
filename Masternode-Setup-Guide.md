1) ### Open your wallet, go to console and type:
>             getaccountaddress MN


2) ### After you get your address type:
>             masternode genkey

3) ### Send exactly 5000 GCH to address generated in the first step (OBS: DON'T use AnonSend)

4) ### Wait for 13 confirmations

5) ### Go back on the console and type:
>             masternode outputs

6) ### Save the output content got on STEP 5, close your wallet, open the file galaxycash.conf located in GalaxyCash data folder and comment # on the beginning of the rpcconnect line:
>             #rpcconnect=127.0.0.1

7) ### Open the file galaxycash.conf located in GalaxyCash data folder and add the following lines below:
>             masternode=1
>             masternodeaddr=YOUR_DEDICATED_IP:51315
>             masternodeprivkey=THE KEY WHAT YOU GOT ON STEP 2
>             externalip=YOUR_DEDICATED_IP
>             nlogtimestamps=1
>             txindex=1
>             mnconflock=1
>             stake=0
>             staking=0

8) ### Create a file called masternode.conf in the GalaxyCash data folder and add the following parameters:
*           MN_ALIAS DEDICATEDIP:51315 MASTERNODE_PRIVKEY TRANSACTION_HASH INDEX

>             MN_ALIAS = Name defined on the first step (on the tutorial is MN1) 
>             DEDICATEDIP = Your dedicated external IP 
>             MASTERNODE_PRIVKEY = The private key got on STEP 2 
>             TRANSACTION_HASH = First data returned after typed the command on STEP 5 
>             INDEX = Second data returned after typed the command on STEP 5 

9) ### Open your wallet and wait for network shows that your new masternode is active! (you can wait few minutes and use the command masternode status on console to check)