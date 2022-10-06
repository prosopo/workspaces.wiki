Our software is broken down into the following repos:
* [workspaces](https://github.com/prosopo-io/workspaces) (this repo): integration of several sub-repos into an npm workspace for development and testing of JavaScript based CAPTCHA.
* [provider](https://github.com/prosopo-io/provider): a NodeJS and MongoDB based implementation of the Provider API to supply CAPTCHA challenges.
* [scripts](https://github.com/prosopo-io/scripts): docker compose scripts to setup a Substrate node and MongoDB instance. The Substrate node provides the web3 blockchain interaction and houses a deployed Prosopo smart contract. Meanwhile, the MongoDB instance holds CAPTCHA data (e.g. images).
* [contract](https://github.com/prosopo-io/contract): TypeScript implementation of CAPTCHA challenges. This communicates with `protocol` to interface with the smart contracts.
* [protocol](https://github.com/prosopo-io/protocol/): the `ink!` based Prosopo smart contract to facilitate web3 based CAPTCHA challenges.
* [procaptcha](https://github.com/prosopo-io/procaptcha): TypeScript implementation of CAPTCHA challenges for clients. This is intended to be added to a website or app to provide the CAPTCHA to its users. This uses `contract` to interact with the smart contracts in a web3 setting.
* [procaptcha-react](https://github.com/prosopo-io/procaptcha-react): React component of the `procaptcha` module.
* [client-example](https://github.com/prosopo-io/client-example): an example of how to add `procaptcha-react` to a React based website. This can handle web2 or web3 users.
* [demo-nft-marketplace](https://github.com/prosopo-io/demo-nft-marketplace): a fork or an open-source Rarible based NFT marketplace. This has been modified to add procaptcha, providing human verification to a web3 dApp.
* [prosopo-website](https://github.com/prosopo-io/prosopo-website): the prosopo website.
* [cli](https://github.com/prosopo-io/cli): command line system for building and deploying 
* [integration](https://github.com/prosopo-io/integration): all-in-one mix of all prosopo software for an end-to-end CAPTCHA implementation.
* [dapp-example](https://github.com/prosopo-io/dapp-example): example of how to call the Prosopo smart contract (held in `protocol`) from another smart contract.

Each repo comes with a README describing how to get started. `env` files are provided to manage various configurations, though store no secrets; these should be used as a template starting point to setup your environment.
