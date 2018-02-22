1) ### Send exactly 5000 GCH to address generated in the first step Guide 1 (OBS: DON'T use AnonSend)
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/sendto1.png)

2) ### Wait for 13 confirmations

3) ### Go back on the console and type:
>             masternode outputs
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/outputs1.png)

4) ### Add the following parameters to masternode.conf:
*           MN_ALIAS DEDICATEDIP:7604 MASTERNODE_PRIVKEY TRANSACTION_HASH INDEX

>             MN_ALIAS = Name defined on the first step (on the tutorial is MN2) 
>             DEDICATEDIP = Your dedicated external IP 
>             MASTERNODE_PRIVKEY = The private key got on STEP 2(Guide 1) 
>             TRANSACTION_HASH = First data returned after typed the command on STEP 3 
>             INDEX = Second data returned after typed the command on STEP 3

>             MN2 127.0.0.1:7604 35SP1bE9qHGmpD8KKHgKrAmLtVwAbKAwRUzAXaYdAXf2MkVvLpo a15d7288b22f2b8ec3d251cb2376240c87485b5fc6c454303240ce9fe44b1bfd 0

5) ### Open your wallet and wait for network shows that your new masternode is active! (you can wait few minutes and use the command masternode status on console to check) 

6) ### Goto masternodes page and check masternode online
![](https://github.com/galaxycash/galaxycash/blob/master/doc/masternode/mn.png)

### For start idle nodes use commands masternode start-alias, masternode start-many
