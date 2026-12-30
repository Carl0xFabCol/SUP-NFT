# SUP NFT

> [!NOTE]
> Learning exercise from 2025, kept for reference and no longer maintained. Not audited: do not use it with real funds.
> For my current work, see [nft-marketplace](https://github.com/Carl0xFabCol/nft-marketplace).

An ERC-721 collection with a fixed supply, mint price and maximum mint per transaction. Burning a token returns its mint price to the owner.

Built with [Foundry](https://book.getfoundry.sh/) and OpenZeppelin. The contract is in `src/SupNFT.sol`, its tests in `test/` and the deployment script in `script/`.
