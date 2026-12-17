# Flik Connect seller verification

[Flik Connect](https://flikconnect.com/) operates an independent Venice AI seller on AntSeed. This repository hosts its [public ownership proof](./antseed.json).

| Field | Expected value |
| --- | --- |
| GitHub login | [FlikConnect](https://github.com/FlikConnect) |
| AntSeed peer ID | `6d8b192e9eebaeb3f226757ad6e5daeb0778341f` |
| Domain | [flikconnect.com](https://flikconnect.com/) |

## Check a route

1. Open [Buy](https://flikconnect.com/buy#models) and select a live offer.
2. Compare the part before `@` in the routing ID with the peer ID in [antseed.json](./antseed.json). Check the exact service ID after `@`.
3. Check the current quote in your AntSeed buyer before submitting a request. If you already sent one, compare the response's `x-antseed-peer-id` header with the same ID.

The proof links this GitHub login to a peer. It makes no claim about current availability, prices, service quality or payment.

[AntSeed routing guide](https://antseed.com/docs/api/routing/) · [Flik documentation](https://flikconnect.com/docs) · [Activity and settlements](https://flikconnect.com/live)

Never post a key, wallet signature, prompt or full response in an issue.
