ME PASS – Community Guide and User Assistance

Project: ME PASS – Community Guide and User Assistance
Team: BFX
Hackathon: Meta Earth HARBOR 2026
Category: Developer Tools & Infrastructure
Repository: https://github.com/bemanetyxavier-art/ME-PASS-Community-Guid

1. Project Overview

ME PASS is an independent community guidance and technical assistance project designed to help users understand and navigate the Meta Earth ecosystem.

The project combines educational resources, practical user support, and lightweight technical tools connected to the ME Network Testnet.

Its objective is to make blockchain-related information easier to access, understand, and verify.

2. Problem Statement

New users may face difficulties when exploring a blockchain ecosystem, including:

- Understanding the first steps to get started.
- Learning how to use available ecosystem features.
- Identifying basic security practices.
- Checking network connectivity.
- Finding and understanding public transaction information.

ME PASS addresses these challenges through a simple, accessible, and educational interface.

3. Target Users

ME PASS is designed for:

- New users discovering the Meta Earth ecosystem.
- Community members who need practical guidance.
- Users who want to check public ME Network information.
- Beginners learning basic blockchain concepts and security practices.

4. Core Features

4.1 Community Guidance

The main website provides educational sections, account guidance, Daily Check-in information, security recommendations, frequently asked questions, and contact options.

4.2 ME Network Connectivity Test

A dedicated tool communicates with the ME Network Testnet REST API and retrieves public node information.

Verified test result:

- Network ID: "mechain_400-1"
- Node version: "0.37.5"
- Connection status: Successful

4.3 ME Network Dashboard

The dashboard displays basic network information, connection status, and the latest successful check time.

4.4 Public Transaction Checker

The transaction checker retrieves publicly available transaction information from the ME HUB Testnet REST API.

It can display:

- Transaction status.
- Transaction hash.
- Block height.
- Timestamp.
- Gas wanted and gas used.
- Memo when available.

A successful test transaction lookup has been verified on the testnet.

5. ME Network Integration

ME PASS uses the ME Network Testnet REST API to retrieve public blockchain and network information.

The current implementation includes read-only API requests to:

- Node information endpoint:
  "https://beta-hub-1317.explorer-testnet.me/cosmos/base/tendermint/v1beta1/node_info"

- Transaction query endpoint:
  "https://beta-hub-1317.explorer-testnet.me/cosmos/tx/v1beta1/txs/{hash}"

These integrations demonstrate practical communication with ME Network infrastructure.

6. Security and Transparency

ME PASS is an independent, non-official community project.

The current technical tools:

- Read publicly available network information.
- Do not request private keys or recovery phrases.
- Do not connect to user wallets.
- Do not initiate token transfers.
- Do not execute smart contracts.

The project clearly distinguishes verified technical functionality from planned future improvements.

7. Project Roadmap

Future development may include:

- Improving the user experience.
- Expanding educational resources.
- Adding more public network data visualizations.
- Improving technical documentation.
- Exploring additional ME Network integrations.

Any future feature will be implemented and tested before being presented as operational.

8. Project Access

Main website:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/

Network connectivity test:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-test.html

Network dashboard:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-dashboard.html

Transaction checker:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/transaction-checker.html

9. Project Mission

Our mission is to make the ME Network ecosystem easier to understand and explore through accessible community guidance, transparent information, and practical technical tools.

Built by Team BFX for HARBOR 2026.