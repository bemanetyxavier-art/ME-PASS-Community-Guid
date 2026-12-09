# ME-PASS-Community-Guid
Community Guide and User Assistance for Meta Earth Network 

## 1. Project Overview

ME PASS – Community Guide BFX is an independent educational project designed to help users better understand the Meta Earth ecosystem.

The project provides simple explanations, practical guidance, and digital security awareness resources, especially for beginners.

Our mission is to make information more accessible, encourage responsible digital practices, and promote community learning.

## 2. Problem Statement

New users may face difficulties understanding platform features, finding reliable information, and recognizing online security risks.

A lack of accessible educational resources can make the user experience more complicated.

## 3. Our Solution

ME PASS – Community Guide BFX offers a simple and accessible learning platform with:

- Step-by-step educational guidance.
- Digital security recommendations.
- An interactive knowledge quiz.
- Frequently asked questions.
- Community assistance.

## 4. Key Features

### Educational Guide
Provides structured explanations to help beginners understand the ME PASS ecosystem.

### Digital Security
Promotes responsible practices, account protection, and awareness of online risks.

### Interactive Security Quiz
Allows users to test their knowledge through a five-question interactive quiz.

### Frequently Asked Questions
Provides answers to common questions and directs users toward official resources.

### Community Assistance
Offers a contact option to help users understand the educational guide.

## 5. Current Project Status

The project currently includes:

- A responsive educational website.
- A structured community guide.
- An interactive security quiz.
- A FAQ section.
- A community contact section.

The next development phase focuses on technical integration with ME Network.

## 6. Technology Stack

The project is developed using:

- HTML5 for the website structure.
- CSS3 for the visual design and layout.
- JavaScript for interactive features, including the security quiz.
- GitHub for source code management.
- GitHub Pages for website hosting.

## 7. ME Network Integration

ME Network integration is a key objective of the next development phase.

The team aims to explore the official Meta Earth developer tools and SDK to implement a functional feature connected to ME Network.

This integration is not yet completed. It will be tested and documented before being presented as an implemented feature.

## 8. Project Vision

Our vision is to make digital learning more accessible, strengthen user awareness, and encourage safer participation in the Meta Earth ecosystem.

## 9. Access and Usage

The project is available online through GitHub Pages:

https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/

Users can access the educational guide, explore the security recommendations, complete the interactive quiz, and consult the FAQ.

## 10. Development Roadmap

Our next priorities are:

- Explore and implement a functional ME Network integration.
- Test the integration on the appropriate network environment.
- Document technical implementation and verifiable results.
- Improve the user experience.
- Expand educational resources for the community.

## 11. Disclaimer

ME PASS – Community Guide BFX is an independent, community-driven educational project.

It is not an official Meta Earth or ME PASS service and is not affiliated with or endorsed by Meta Earth.

For account-related matters, users should consult official Meta Earth resources.

## 12. ME Network Testnet Connectivity Test

The BFX team has developed a dedicated web page to test connectivity with the ME Network Testnet.

### Test Results

The connection test successfully retrieved node information from the ME Network REST API.

- **Connection status:** Successful
- **Network ID:** `mechain_400-1`
- **Node version:** `0.37.5`
- **API endpoint:** `https://beta-hub-1317.explorer-testnet.me/cosmos/base/tendermint/v1beta1/node_info`

### How to Verify

1. Open the BFX ME Network Test page:
   https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-test.html
2. Click the "Test Network Connection" button.
3. Check the returned network ID and node version.

### Current Technical Scope

This implementation demonstrates successful read-only communication with the ME Network Testnet REST API.

It does not yet perform an on-chain transaction or smart contract interaction. Further integration is part of the project's development roadmap.

## 13. BFX ME Network Dashboard

The BFX team has developed a web-based dashboard to monitor basic ME Network Testnet connectivity.

### Dashboard Access

Live dashboard:
https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/network-dashboard.html

### Current Features

- Test connectivity with the ME Network Testnet REST API.
- Display the network identifier.
- Display the node software version.
- Show the date and time of the latest successful check.
- Provide basic connection error handling.

### Technical Scope

The dashboard currently performs read-only API requests. It does not execute blockchain transactions, connect a wallet, or interact with smart contracts.

This dashboard is an additional technical component of the ME PASS community project.


## 14. ME HUB Testnet Transaction Checker

The BFX team has developed a transaction verification tool for the ME HUB Testnet.

### Live Tool

Access the transaction checker:

https://bemanetyxavier-art.github.io/ME-PASS-Community-Guid/transaction-checker.html

### Tested Features

- Retrieve public transaction information from the ME HUB Testnet REST API.
- Validate transaction hash format.
- Display transaction status (Success or Failed).
- Display transaction hash and block height.
- Display transaction timestamp.
- Display gas wanted and gas used.
- Display transaction memo when available.

### Test Results

A real existing Testnet transaction was successfully retrieved and verified.

- **Network:** ME HUB Testnet
- **Network ID:** `mechain_400-1`
- **Transaction status:** Success
- **Block height:** 5759692
- **API response:** Successful

### Security and Technical Scope

The tool only reads publicly available blockchain information.

It does not connect to wallets, request private keys, transfer tokens, or execute smart contracts.

This feature demonstrates the BFX team's practical integration with the ME HUB Testnet REST API.


## Team

**Team Name:** BFX

**Project:** ME PASS – Community Guide and User Assistance
