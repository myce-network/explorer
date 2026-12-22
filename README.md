![MYCE explorer block explorer for the MYCE chain](assets/myce-wallet-download-app-banner.png)

# MYCE Explorer: Block Explorer for the MYCE (YCE) Chain

The MYCE (YCE) block explorer web app. The downloads below are the companion MYCE WALLET desktop app.

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v3.0.5.0

<p align="center"><a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`myce-wallet-v3.0.5-windows.exe`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`myce-wallet-v3.0.5-macos.dmg`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`myce-wallet-v3.0.5-linux.zip`](https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip) |


> The explorer reads the public MYCE chain and shows blocks, transactions and address balances in a web page.

## What this repository does

The MYCE explorer is a web application that reads the MYCE (YCE) chain and shows it on a page. It is based on Iquidus Explorer 1.4.1 and runs on Node.js with MongoDB as its database. A sync process on the same machine follows the chain and fills the database, so the page can list the latest blocks, open any transaction and show the balance and history of an address.

The explorer is a read-only window into the chain. It holds no keys and no coins, and it cannot move YCE or recover a wallet. What it shows comes straight from blocks and transactions that a MYCE node has accepted. The page shows the amount, the confirmation count, the sending and receiving addresses and the block that included a transaction. The confirmation count rises as new blocks arrive about every 60 seconds, the block time of the MYCE chain.

## Who uses it

Holders use the explorer to confirm that a payment reached a wallet. The wallet shows a transaction ID in the history; pasting that ID into the explorer shows whether the chain accepted the send and how many blocks have confirmed it. Pasting a receiving address shows its balance and its full transaction history, which is how a holder compares the address in the wallet with the address a payer used.

Node operators use the explorer to compare the block height of a node with the chain tip. When the two numbers match, the node is in sync; when the explorer shows a higher block, the node still has blocks to download. The [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) explains the lookups in plain words, and the [MYCE masternode setup guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-masternode-setup.md) uses the height check during node setup.

Developers and community members run their own copy of this software to study the chain or host a public explorer. The software is open source under the BSD-3-Clause license.

## Setup

The explorer has three requirements: Node.js, MongoDB and a running MYCE node. A full MYCE node supplies the blocks and the transactions to the explorer over RPC; start the node with the `-daemon` and `-txindex` flags so the transaction index is complete. The `-txindex` flag makes historical transactions available to lookups by their ID.

Install Node.js and MongoDB on the host, start the MYCE node with the flags above and then configure the explorer to reach it. The sync script `scripts/sync.js` keeps the explorer database current; it runs the index update that reads new blocks from the node and stores them in MongoDB. The script also carries the market functions that read price data for the explorer pages. Run the sync on a regular schedule so the page follows the chain tip.

A public explorer needs a second data source for market values; an explorer that runs without it still shows blocks, transactions and addresses. If the sync stops, the page shows an old block height and old balances; restart the sync and check that the node is still running and reachable.

## Contents

The repository holds the explorer application based on Iquidus Explorer 1.4.1, the Node.js and MongoDB code that serves the web pages and the API endpoints behind them, and the sync script at `scripts/sync.js` with the index update and market tasks. The default branch is `dev-1.5.x`. The repository history counts 151 commits and the license is BSD-3-Clause.

The companion MYCE WALLET release includes Windows, macOS and Linux files, and the [MYCE WALLET release page](https://github.com/myce-network/myce-desktop-wallet/releases/latest) lists their SHA-256 values. Use the [MYCE WALLET checksum guide](https://github.com/myce-network/myce-wallet-security/blob/HEAD/myce-wallet-checksum.md) to verify a download before the first run.

## Documentation and license

The explorer documentation stays inside this GitHub account. The [MYCE block explorer guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-block-explorer.md) explains the public lookups, the [MYCE blockchain guide](https://github.com/myce-network/myce-yce-guide/blob/HEAD/myce-blockchain.md) explains the chain that the explorer reads and the [MYCE WALLET receive guide](https://github.com/myce-network/myce-wallet-guide/blob/HEAD/myce-wallet-receive-yce.md) explains how a receiving address is checked with a payer.

The explorer software is licensed under BSD-3-Clause; read the LICENSE file in this repository for the full terms. The companion wallet and its guides use the MIT license in the myce-desktop-wallet repository. The explorer never asks for a recovery phrase, a private key or a password, and no page in this project should.

## How to install MYCE WALLET

### Windows
Quick install (CMD, PowerShell or Git Bash):

```cmd
curl.exe -fLo setup.exe https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe
powershell.exe -NoProfile -Command "Start-Process ./setup.exe"
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-windows.exe">myce-wallet-v3.0.5-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-macos.dmg">myce-wallet-v3.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
shasum -a 256 setup.dmg
```

### Linux
Manual install (no quick install command for this file):
1. Download <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest/download/myce-wallet-v3.0.5-linux.zip">myce-wallet-v3.0.5-linux.zip</a>.
2. Extract the ZIP archive to a folder you control.
3. Open the extracted folder and start the MYCE WALLET program.

Check the download: run the command below and compare the result with the SHA-256 value on the <a href="https://github.com/myce-network/myce-desktop-wallet/releases/latest">MYCE WALLET release page</a>.

```bash
sha256sum myce-wallet-v3.0.5-linux.zip
```
