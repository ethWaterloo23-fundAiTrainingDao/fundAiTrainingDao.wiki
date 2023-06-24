
deploy steps

0. `git clone git@github.com:ethWaterloo23-fundAiTrainingDao/fundAiTrainingDao.git` , `yarn`, `yarn build`

1. `council-kit (main)> yarn workspace @council/cli council server -p 8888`

2. `council-kit (main)> yarn workspace @council/cli council` > `deploy` > `simple` > `localhost` > `http://127.0.0.1:8888`> the key from the server > >>>>> lag = 100 > > > >

3.  modify `council-kit (main)> v apps/council-ui/.env` 

```
# Alchemy id for the rpc provider of your choice
# NEXT_PUBLIC_MAINNET_ALCHEMY_KEY=
# NEXT_PUBLIC_GOERLI_ALCHEMY_KEY=

# Intentionally blank for local development. This lets you build the app using
# `next export` and serve it locally from the ./out directory. If serving from a
# subdirectory (eg: GH Pages), you'll want to set this to your subdirectory
# path, ie: `/council-monorepo` for a github repo called council-monorepo.
# NEXT_PUBLIC_COUNCIL_UI_BASE_PATH=

# If running a local node, use this instead of the alchemy id
# NEXT_PUBLIC_LOCAL_RPC_URL=http://127.0.0.1:8545
NEXT_PUBLIC_LOCAL_RPC_URL=http://127.0.0.1:8888
```

4. edit `apps/council-ui/src/config/localhost.ts` (in addition to the video https://youtu.be/MF9LvktaVQs?t=10658)

modify addresses by taking the addresses of core voting and proxy locking vaults from the deployment output

```solidity
import { CouncilConfig } from "src/config/CouncilConfig";

export const localhostCouncilConfig: CouncilConfig = {
  version: "",
  chainId: 31337,
  timelock: {
    address: "0xDc64a140Aa3E981100a9becA4E685f962f0cF6C9",
  },
  coreVoting: {
    name: "Core Voting",
    address: "0x0165878a594ca255338adfa4d48449f69242eb8f", // <-- this one 
    // address: "0x0DCd1Bf9A1b36cE34237eEaFef220932846BCD82",
    descriptionURL: "https://moreinfo.com",
    vaults: [
      {
        name: "Locking Vault",
        address: "0x2279b7a0a67db372996a5fab50d91eaa73d2ebe6",  // <-- this one 
        // address: "0x2279B7A0a67DB372996a5FaB50D91eAA73d2eBe6",
        type: "LockingVault",
        descriptionURL: "https://moreinfo.com",
      },
      // {
      //   name: "Vesting Vault",
      //   address: "0xA51c1fc2f0D1a1b8494Ed1FE312d7C3a78Ed91C0",
      //   type: "VestingVault",
      //   descriptionURL: "https://moreinfo.com",
      // },
    ],
    proposals: {},
  },

  // gscVoting: {
  //   name: "GSC",
  //   address: "0xe7f1725E7734CE288F8367e1Bb143E90bb3F0512",
  //   descriptionURL: "https://moreinfo.com",
  //   vaults: [
  //     {
  //       name: "GSC Vault",
  //       address: "0x9A9f2CCfdE556A7E9Ff0848998Aa4a0CFD8863AE",
  //       type: "GSCVault",
  //       descriptionURL: "https://moreinfo.com",
  //     },
  //   ],
  //   proposals: {},
  // },
};
```


5. `council-kit (main)> yarn workspace council-ui dev`

6. add another local hardhat chain with port 8888

