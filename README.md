# StockPriceEmailer

A serverless job that emails you daily stock prices.

## Overview

StockPriceEmailer runs on AWS Lambda with Node.js. It fetches prices for a list of tickers from Yahoo Finance and sends them by email through AWS SES, triggered every 24 hours by EventBridge.

## Features

- Fetches prices for a configurable list of tickers
- Sends a formatted email through AWS SES
- Scheduled every 24 hours with AWS EventBridge
- IAM policy limited to SES access
- Lambda layer for the Node.js dependencies

## Tech Stack

- **Language:** JavaScript (Node.js)
- **Tools:** AWS Lambda, AWS SES, AWS EventBridge, AWS IAM, yahoo-finance2

## Architecture

`index.js` is the Lambda handler. It calls Yahoo Finance for each ticker through `yahoo-finance2` and sends the result with the SES client in `us-east-1`. `IAM.json` holds the policy the function needs.

## Getting Started

### Prerequisites

- An AWS account with SES set up and a verified sender
- Node.js and npm

### Installation

```sh
git clone https://github.com/aprameyak/StockPriceEmailer.git
cd StockPriceEmailer
```

### Usage

Set the ticker list and recipient in `index.js`, package the function with its dependencies (a Lambda layer works), attach the policy from `IAM.json`, and schedule it with an EventBridge rule.

## License

MIT. See [LICENSE](LICENSE).
