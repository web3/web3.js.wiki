## October 26, 2021 Notes
<u>**Updates**</u><br><br>
**Attendance**
- Wyatt, Alex, Junaid, Nazar, Phil, Mike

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

---

**Phil**
- CSCON[1] will include a presentation from Web3.js. Unsure at the moment what will be demoable by Dec 1, but goal is to at least present what we are working on as part of the 4.x rewrite and help users anticipate what to expect.
- Web3js.org landing page being finalized for launch. Discussions still ongoing about how everything will connect together.
- Initial plan to setup direct Web3JS Project &lt;&gt; Web3JS User communications. Anticipate a mailing list type newsletter for important updates focused specifically on web3.js

---

<u>*Additional Notes*<u/><br><br> 
- Phil: Main goal for this week is to fix up our release process and build issues with 1.x releases and expand release management tasks to the rest of the team. 

- We should investigate [#4500 Nonce value is same when using two instance for two chains](https://github.com/ChainSafe/web3.js/issues/4500). Need to determine priority of this issue. Reproducable repo link provided by community member.

- Junaid: We have duplicate issues under `web3-eth`. 
    - Wyatt will close the duplicate issues and link to the epics.

---

## October 12, 2021 Notes
<u>**Updates**</u><br><br>
**Attendance**
- Wyatt, Junaid, Nazar, Phil

**Wyatt**
- Eth consensus JSON RPC support complete (#4374)
    - Just need to write tests
- Need to coordinate and update with Junaid about JSON RPC types and other merge conflicts.
- ESLint: Config package.json was hard-coded to specific versions, not `^x.x.x` which causing mismatch of diversion installs. Fix included with http package.
- Http PR ready for review, will open up new PR for missing unit tests.

---

**Alex**
- #4352: Added width for the function
- #4351: Started working on bloom filters.

---

**Junaid**
- web3-providers-ws:
    - Need to add events and tests.
- Few changes in web3 base class: RequestMethod
    - Tailored for 1193 and not good for websocket
- Approved #4455 and merged

---

**Nazar**
- #4447, #4451, #4459 requesting reviews.

## September, 26, 2021 Notes
<u>**Updates**</u><br><br>
**Attendance**
- Wyatt, Junaid, Nazar, Phil
