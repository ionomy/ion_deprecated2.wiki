## Preparing for ion fork using Linux command line

**Stop previous iond instance. (browse to where your daemon is located)**

`./iond stop`
 
**Prepare the new Ioncoin Data directory while in your <user> directory**

`cd`
`sudo mkdir .ioncoin`
 
**Copy your wallet.dat to the new directory while in your <user> directory**

`sudo cp ~/.ionomy/wallet.dat ~/.ioncoin/wallet.dat`
 
**Copy your ion.conf to the new directory while in your <user> directory**
 
`sudo cp ~/.ionomy/ion.conf ~/.ioncoin/ioncoin.conf`
 
**Delete previous ION installation**
 
`cd`
`sudo rm -rf ion`
 
Your system is now ready to upgrade to the new version. 

Proceed with compiling a new daemon or qt following the build guides located at: https://ionomy.zendesk.com/hc/en-us/articles/115002394047-How-To-Compile-iond-and-ion-qt-from-Source