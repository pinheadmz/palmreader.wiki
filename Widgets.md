# Page 1: Dashboard

<img width="1536" alt="page1" src="https://user-images.githubusercontent.com/2084648/195585936-f5ab9695-274b-4def-992b-a2362af12c1e.png">

## Debug Log

No controls, fed by the hsd logger output. Errors and messages from Palm Reader are also inserted.

## Node Status

Displays current information about the node and wallet including sync progress, network and hsd version.

## Wallet List (W)

Lists available wallets from the database path indicated. Select wallet from list by double-clicking or using arrow keys and `enter`. Currently selected wallet is indicated by `>>`.

## Account List (A)

Lists available accounts from the wallet indicated. Select account from list by double-clicking or using arrow keys and `enter`. Currently selected account is indicated by `>>`.

## Wallet History (S)

Displays 200 most recent transactions from selected wallet/account history. Table lists abbreviated txid, confirmation time and count, affected balance to change to selected account and summary of covenant actions. Select transaction from list by double-clicking or using arrow keys and `enter`. Transaction details will pop up in `Inspect Transaction` modal.

## Details: Selected wallet / account (D)

Indicates name of currently selected wallet and account, balance, configuration and metadata. Current receive address and xpub are also included. Double-clicking or pressing `enter` on a row will copy the data (like the receive address) to the clipboard.

If current account is new multisig, this widget will offer an input field to paste co-signer xpubs. Once `n` xpubs have been imported, the account is initialized and the display will return to normal.

<img width="706" alt="details-ms" src="https://user-images.githubusercontent.com/2084648/195588370-6655c9ac-2787-42db-8b4f-47ec39c0e692.png">

## Names (N)

Lists all names watched by the wallet (in all accounts, regardless of selected account). Names are sorted in alphabetical order but may be filtered using the checkboxes:

- [ ] By State: Sort names by auction state ("BIDDING", "REVEAL", etc)
- [ ] Owned: Only show names that are owned by the currently selected wallet
- [ ] <100 days: Only show names that will expire in less than 100 days without renewal

Double-clicking or pressing `enter` on a name will select it in the [`Actions`](#actions-x) widget and show metadata there.

## Actions (X)

Displays information about any name and offers available actions depending on the current state of that name. Tables of name status metadata and known bid/reveal history are scrollable. Names can be typed in or selected from the [`Names`](#names-n) widget. All actions will open the `Sign Transaction` modal for finalization.

### Open a name

Type in the name and click OPEN.

<img width="708" alt="open" src="https://user-images.githubusercontent.com/2084648/195590616-ed024f56-8b8f-4db3-b3c6-a1ed1fca3642.png">

### Bid on a name

Type in the name, secret bid value and total output lockup amount, click BID. 

<img width="706" alt="bid" src="https://user-images.githubusercontent.com/2084648/195590612-06527693-acd1-41a0-b44a-2f7075de9da7.png">

## Reveal / Redeem a bid on a name

Type in the name and click REVEAL or REDEEM.

<img width="705" alt="reveal" src="https://user-images.githubusercontent.com/2084648/195590611-5aee3bd6-ec05-433d-92d4-d24b7a8fc051.png">

## Register a won name

Type in the name and click REGISTER. This will open the `Update Records` modal to insert DNS records for your name.

<img width="706" alt="register" src="https://user-images.githubusercontent.com/2084648/195590609-f14817cb-6122-424e-bd68-47f615514ba6.png">

## Transfer / Update / Renew an owned name.

Click RENEW to renew a name. Click UPDATE to open the `Update Records` modal and edit DNS records. To transfer a name, enter the recipient address and click TRANSFER.

<img width="705" alt="owned" src="https://user-images.githubusercontent.com/2084648/195590607-96268ff7-f832-439b-8c65-149163fcf3b8.png">

## Finalize a name transfer.

Atomic swap or "finalize with payment" is not yet supported. Click FINALIZE, CANCEL, or REVOKE to finish the transfer.

<img width="706" alt="finalize" src="https://user-images.githubusercontent.com/2084648/195615488-0234452a-5fa1-4e6d-8734-3f5b3b73fc87.png">

## Create Transaction (T)

Enter recipient address and amount. Fee is set automatically by the wallet using the hsd fee estimator and updates periodically. May be manually adjusted. Click Create TX to confirm details on the `Sign Transaction` modal.





# Page 2: Advanced

<img width="1536" alt="page2" src="https://user-images.githubusercontent.com/2084648/195585935-ac43c82a-f937-462f-a1c8-c963b7926f5b.png">
