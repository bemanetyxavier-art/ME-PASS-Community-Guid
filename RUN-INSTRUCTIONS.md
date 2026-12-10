ME PASS – Run Instructions

Team: BFX
Hackathon: HARBOR 2026
Project: ME PASS – Community Guide and User Assistance

1. Requirements

No local installation is required to test the online version.

A modern web browser and an internet connection are sufficient.

2. Access the Main Application

Open:

https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/

The main page provides community guidance, educational information, security recommendations, FAQs, and contact options.

3. Test the Network Connectivity Tool

Open:

https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-test.html

Steps:

1. Open the page in a browser.
2. Click the network connection test button.
3. Wait for the API response.
4. Verify the network identifier and node version.

Expected previously verified results:

- Network ID: "mechain_400-1"
- Node version: "0.37.5"
- Connection status: Successful

4. Test the Network Dashboard

Open:

https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-dashboard.html

Steps:

1. Open the dashboard.
2. Run the connectivity check if required.
3. Review the network identifier.
4. Review the node version.
5. Check the latest verification time.

5. Test the Transaction Checker

Open:

https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/transaction-checker.html

Steps:

1. Open the transaction checker.
2. Enter a valid 64-character hexadecimal transaction hash from ME HUB Testnet.
3. Submit the query.
4. Review the transaction information returned by the API.
5. Use the explorer link to inspect public blockchain information.

A previously tested transaction returned:

- Status: Success
- Block height: "5759692"
- Gas wanted: "40683"
- Gas used: "40683"

These values are an example of a previously verified test, not a guarantee that every transaction will return the same result.

6. Technical Architecture

The application uses browser-based HTML, CSS, and JavaScript.

The technical tools communicate with the ME Network Testnet through public REST API endpoints.

The current tools perform read-only queries. They do not require wallet connection, private keys, token transfers, or smart contract execution.

7. Troubleshooting

If a tool does not load:

- Check the internet connection.
- Refresh the page.
- Try again later if the testnet API is temporarily unavailable.
- Verify that the entered transaction hash is valid and belongs to the supported testnet.

8. Security Notice

ME PASS is an independent, non-official community project.

Never enter a wallet recovery phrase or private key into the application.

Team BFX – HARBOR 2026