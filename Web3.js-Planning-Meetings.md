## October 26, 2021 Notes
**Wyatt**
- Review PR for [SubscriptionManager and RequestManager (#4478)](https://github.com/ChainSafe/web3.js/pull/4478)
- Merged into working web3-eth branch

***

**Alex**
-Added more test cases</li>
- Switched ethers.js for hashing encoding tests
    - We now use js-sha3 for tests
- Looking into open PRs and validation functions + testing

***

**Junaid**
- Investigating why build sizes on 1.x are so large from previous. We are on the right track to find solution.
- 2 PRs waiting for approvals
    - [#4496: init web3 eth accounts 4.x](https://github.com/ChainSafe/web3.js/pull/4496)
    - [#4424: documentation update](https://github.com/ChainSafe/web3.js/issues/4424)

***

**Nazar**
- Was able to reduce build size to 1.68mb using the exact same dependencies used on `1.5.3`.
    - Size problem is within `ethereumjs-tx` bug fixes which are important for EIP-1559 transactions.
    - `ethereumjs-common` package `2.5.0` is about 3.5x larger.  We could lock it to `2.4.0` and it would be fine, but not recommended as described.
![](https://i.imgur.com/ku9pb7h.png)
- Before implementing fixes on `1.6.1`, package size is about 2.4mb (almost +1mb from `1.5.3`).
    - Fixes are just downgrading and fixing the versions
- Still investigating to see how we can utilise the latest `ethereumjs` package while maintaining a small bundle size