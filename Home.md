Welcome to the smellycoin wiki


# what is smellycoin? 

Smellycoin was originally a fork of [Naivecoin](https://github.com/conradoqg/naivecoin) -- i highly recommend checking their project out as it shows the original source code of both smellycoin and naivecoin, the "parent" of smellycoin. (though smellycoin is not affiliated with naivecoin.) 

## why use smellycoin? 

why would someone want to use smellycoin?
well first of all smellycoin was written for a few things, 
- ease of use
- inclusivity (it doesnt require much to mine smellycoin / to run a node) 
- good for devs "scalable" (there aren't tokens or web3 etc so theres no shitcoining) 
- general fun its technically a meme coin
- easy to run as it is written in NODE JS and doesn't need to be compiled to be run
- low fees around about 0.0000001 or about 0.002162 USD in BTC at the time of this writing 6/15/2022
so why use smellycoin, as there are other currencys like this. 
to begin, smellycoin is ez to use to make your own blockchain as there arent forced nodes that you immediately connect to like on other chains source codes.
it is ez to develop with as its RPC is fully public on each node (except mining) and nothing is exposed in the RPC like passwords etc so its safe and scalable. 
smellycoin's transactions are also quite literally instant, this is because they are read from the mempool **and** the hard-saved chain, what this means is when developing something like a wallet for example; the dev gets the option to choose whether or not they accredit balances to addresses on their platforms based upon the mempool and chain or they can choose to have the wallet sync from the hard-saved chain itself. 
- high speed as smellycoin's difficulty only increases by ``15`` every ``150,000`` (150k) blocks, at this rate etherums difficulty for exmaple would only be ``1496.9495`` (``1497.9495`` technically due to the starting dif of 1), while this is still relatively high for a primarly CPU mined blockchain, etherum block height as of this writing ``6/15/2022`` is ``14,969,495`` (nearly 15 million (``15,000,000``) blocks) think about how much higher it would be if they used out difficulty settings... what this also means though, is there is not a set target block time; this also means as the chain gets to be around a few hundred million blocks long (or blocks tall it depends how you look at it...) the chain will start to **significantly** slow down...



one might ask: well is this secure? Couldn't someone make a false TX that's written to the chain because the default RPC's read from the mempool? 

The answer is: No.
This is because transactions cannot be asserted into the mempool if for example the wallet address does not have the correct balance, or the transaction is checked and its signature isnt correct, or other things too (im too lazy to remember rn lmao) 

Ok, so given this, couldn't someone change their node's source code and allow it to assert this transaction into the memory pool? 

No, this is because all nodes share a memory pool together and each one checks and verify's the pool before adding a block. 
I belive this also means the chain is protected from 51% (50%) attacks due to the fact that even if 50% said the TX was allowed, i think i would end up somehow creating its own seperate coin but i'm most likely incorrect, though that would be cool; so yes i think it is **possible** for a 51% (50%) attack to happen, i think there's actually a chance it wouldn't actually work due to the nature of smellycoin's chain. 

Smellycoin also uses passwords and randomization to send and sign transactions; what this means is dev's get to use passwords in their applications rather than privatekeys and annoying keypairs because they are calcluated on the node itself. 













