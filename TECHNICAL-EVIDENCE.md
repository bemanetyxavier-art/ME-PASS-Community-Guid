ME PASS – Technical Evidence Report

Team: BFX
Project: ME PASS – Community Guide and User Assistance
Hackathon: HARBOR 2026
Network: ME HUB Testnet
Network ID: "mechain_400-1"

1. Purpose

This document records the technical tests performed by Team BFX to demonstrate the project's communication with the ME Network Testnet.

The evidence below describes features that have been implemented and tested. It does not claim that unimplemented blockchain operations are available.

2. Network Connectivity Test

Tool: ME Network Connectivity Test

Access:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-test.html

Verified results:

- Connection status: Successful
- Network ID: "mechain_400-1"
- Node version: "0.37.5"

Technical evidence:
The application successfully retrieved public node information through the ME Network REST API.

Endpoint:
"https://beta-hub-1317.explorer-testnet.me/cosmos/base/tendermint/v1beta1/node_info"

3. Network Dashboard

Tool: BFX ME Network Dashboard

Access:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-dashboard.html

Verified capabilities:

- Connect to the ME Network Testnet REST API.
- Retrieve the network identifier.
- Retrieve the node software version.
- Display the latest successful check time.

Observed test results:

- Network ID: "mechain_400-1"
- Node version: "0.37.5"
- Connection: Successful

4. Public Transaction Checker

Tool: ME HUB Testnet Transaction Checker

Access:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/transaction-checker.html

Verified capabilities:

- Validate transaction hash format.
- Retrieve public transaction information.
- Display transaction status.
- Display block height.
- Display gas wanted and gas used.
- Display transaction memo when available.
- Provide a link to the ME HUB Testnet Explorer.

Observed test results:

- Network: ME HUB Testnet
- Network ID: "mechain_400-1"
- Transaction status: Success
- Block height: "5759692"
- Gas wanted: "40683"
- Gas used: "40683"

The transaction lookup returned successfully from the ME Network REST API.

5. Technical Architecture

The current implementation uses browser-based JavaScript and public ME Network REST API endpoints.

The tools retrieve and display publicly available information.

The transaction query endpoint follows this structure:

"https://beta-hub-1317.explorer-testnet.me/cosmos/tx/v1beta1/txs/{hash}"

6. Security and Limitations

The current implementation is read-only.

It does not:

- Connect to a user's wallet.
- Request private keys or recovery phrases.
- Initiate token transfers.
- Execute smart contracts.
- Claim to perform operations that have not been implemented and tested.

7. Verification Procedure

A reviewer can independently verify the tools by opening their live URLs and performing the available checks.

The network connectivity test and dashboard retrieve public node information. The transaction checker retrieves public information for an existing testnet transaction.

8. Conclusion

Team BFX has implemented and tested three practical tools that communicate with ME Network Testnet infrastructure.

These tools demonstrate network connectivity, public data retrieval, transaction information verification, and accessible data presentation.

Further development will focus on expanding the technical capabilities and improving the user experience.

Team BFX – HARBOR 2026