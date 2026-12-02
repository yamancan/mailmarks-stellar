# Clean machine, page step included (2 Dec 2026)

The full README flow on the final deployment from a new, empty linux/amd64 container, with a second approval email
from `mintmarks@trionlabs.dev` (the first email's nullifier is used, so a new record needs a new email). Subject:

```
emailmark mailmarks dc9d4150e53dff4b4bb5054cd365bc138ca28ce8272282b0d5dbfd2f79644415 GAUDWHLQ4JXEM6UZUMIBWSPKXHU4F5J6MBEMIHT4NZBDV4FOXBPYFNAG
```

It approves `reference/hello-release-0.1.1.mjs` (`reference/SHA256SUMS`) for the owner's testnet wallet. The steps and
times are in docs/setup.md, "Full flow from a clean machine, page step included".

| What | Value |
|---|---|
| Transaction | [`c098849b2666950efe01f36a23047d265cd60ec0c650a99e630001f6be1b696e`](https://stellar.expert/explorer/testnet/tx/c098849b2666950efe01f36a23047d265cd60ec0c650a99e630001f6be1b696e) |
| Result | SUCCESS, ledger 6035733, 2 Dec 2026 09:05:11 UTC, source `GAUD…FNAG`, fee charged 34,214,309 stroops |
| Recorded from | the page served by the container (`npm run preview` inside it), opened at http://127.0.0.1:4173 in the Mac's browser, signed with the Varial wallet |
| Proof | [approval-proof.json](approval-proof.json), made inside the container with its network disconnected (public data only: fields, public signals, proof) |
| Check from the container | `Chain.isApproved("mailmarks", dc9d4150…44415)` returned `true` after the record |

Files: [rpc-getTransaction.json](rpc-getTransaction.json) (RPC `getTransaction`: envelope, result and meta XDR) and
[horizon-transaction.json](horizon-transaction.json) (the Horizon record).
