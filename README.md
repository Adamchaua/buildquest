# BuildQuest
> L2 Rollathon Hackathon Submission: Boba Network Bounty

![BuildQuest](https://i.ibb.co/xS2SFrt/Clean-Shot-2565-05-23-at-03-45-29-2x.png)
BuildQuest is a grants and bounties platform for Web3 builders. For this hackathon, we've built a bounty disbursement automation tool that automatically pays out when the contributor's pull request gets merged.

> Try it yourself: https://buildquest.xyz, Follow Our Twitter: [@buildquestxyz](https://twitter.com/buildquestxyz)

### Why BuildQuest?
I started this project with a personal belief that "developers will produce 10x quality work if they work on the thing they love". I think the future of work should be more like building side projects where you do what you consider meaningful and get paid while maintaining full ownership.

In the past few years, we have started to see this kind of work become more popular. We have seen developers shift to Web3, and we have seen more full-time indie hackers, bounty hunters, and open-source contributors. The numbers keep growing. (P.S. I'm also one of them :P)

That's why I wanted to build and experiment with grants and bounty tooling that helps builders iterate on ideas faster and more efficiently.

I also plan to ship more features soon (see the Roadmap section below), and I want to continue building until we reach our mission: "our product can support builders to earn a living by contributing to the projects they love".

### Roadmap & future development
There are 2 aspects that we would like to focus on to achieve our mission.

**1. Grant/Bounty as a Service (GBaaS) for Web3 protocols** - Building tools that help Web3 protocols manage grants and bounties more efficiently and improve the user experience for builders.
  - Features: Grant Analytics Dashboard, Developer Relationship Management, Application Management, Report, Disbursement Tooling, Onboarding Process for upcoming Web3 protocols, etc...
  - How Boba can help us reach our mission: provide support for developing an MVP, collaborate, and partner with us to bring the best user experience to builders and Web3 protocols.

**2. Community-based platform** - Focusing on the builder community. (Think of LinkedIn for Web3 builders.)
  - Features: builder reputation, social networking, and a discovery layer for BUIDL opportunities.
  - How Boba can help us reach our mission: introduce our product to the Boba ecosystem to bootstrap an initial network.

**3. Web2** - Scaling our tooling to Web2 technology companies, since we think some companies and types of work are applicable to this model, such as companies that sell APIs, plugins, or templates.

## Technology
### How it works?
![How it works](https://i.ibb.co/LnfxHn5/Clean-Shot-2565-05-23-at-04-19-53-2x.png)
### Setting up the project
1. Clone this repository
```sh
git clone git@github.com:chunza2542/buildquest.app.git
```
2. Install dependencies
```sh
yarn # or npm install
```
3. Set up your Firebase project
4. Set up frontend environment variables
```
cd packages/react-app && cp .env.example .env && vim .env
```
5. Start react-app (frontend)
```
yarn react-app:start
```
6. That's it

### Tech stack
- Frontend: Firebase Auth/Hosting, React, Ethers.js, RainbowKit
- Backend: Firebase Cloud Functions, Firestore
- Blockchain: Truffle, Solidity

### What I learned from this hackathon
This is my first time writing a smart contract in Solidity and using Truffle for deployment. Love it!

---

Crafted with 🧡 by [@chunza2542](https://twitter.com/chunza2542).
