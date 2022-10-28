These are the services that we use for storage:

First of all, we store all the files (NFT images and music) on our local IPFS repository, see [the page about IPFS](https://github.com/DAOrecords/SoundSplash/wiki/IPFS). After we added the file to our local IPFS repository, we pin it at **three outside services**:

## Pinata
We are using my account ( `ottpeter` ) at the moment for storing the NFTs on Pinata. Unfortunately we are running out of the free plan limit (1GB), I'm not that much worried about that, because we are not solely relying on them. On the long run, we should update our plan, and probably we should use a dedicated account for this purpose. To use the pinning service of Pinata, we need an API key and secret, which is stored in a _.env file_ on the backend directory, on the server. This is how our files that are uploaded on the Admin page looks like from the side of Pinata:  

![Pinata](https://ipfs.io/ipfs/QmWUrGSGbjdft3X5EL56Ldf11htPUiGrmzMfhYUJfU6jsQ)  


## Infura
We are using my account ( `ottpeter` ) here as well. It's not clear to me what is there limit in the free plan. Here are some screenshots about the Infura UI:  

![FirstInfura](https://ipfs.io/ipfs/QmUV9tdm3yF5Lu1AMNRWJGLniwpQPDr1nUM83dqCNW3xFV)  

![SecondInfura](https://ipfs.io/ipfs/QmcJvqpkfb5GRvqWPbGKtvm3YPYnKudi3QYhj8aqiHgLzj)  


## Crust


The code where the pinning happens is [here](https://github.com/DAOrecords/SoundSplash/blob/master/backend/utils/ipfs.js#L32)