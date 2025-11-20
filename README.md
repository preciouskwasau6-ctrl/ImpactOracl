
# ImpactOracl - DePo Aggregator + Donation Module**

A decentralized, on-chain **price oracle aggregator** and **donation management system** built in Clarity for the Stacks blockchain.

This project combines two major components:

1. **DePo (Decentralized Price Oracle) Aggregator**
   A secure, median-based on-chain price aggregation system powered by multiple trusted providers.

2. **CauseFund Donation System**
   A smart-contract–native crowdfunding module that issues NFT donation certificates and supports automated STX disbursement.

---

## **📌 Features**

### **🔷 Price Oracle Aggregator**

* Multi-provider decentralized price submission
* Owner-managed provider whitelist
* Median-based price calculation
* Price staleness protection (block-height expiry)
* Validation of provider price ranges
* Historical price storage
* Configurable thresholds
* Safety checks for:

  * Zero price
  * Extreme deviation
  * Insufficient providers
  * Out-of-range values

### **🔷 Donation & Cause Management**

* Create donation causes with:

  * Name
  * Target amount
  * Recipient address
* Allow users to donate STX to causes
* Issue **NFT donation certificates** for every donation
* Track how much each cause has raised
* Track individual donor activity
* Automatic disbursement to recipients once funding goals are met
* Clean removal of finalized causes

---

## **📂 Contract Architecture**

### **1. Price Oracle Module**

| Component              | Description                                 |
| ---------------------- | ------------------------------------------- |
| `price-providers`      | Whitelisted authorized price submitters     |
| `provider-prices`      | Latest price submitted by each provider     |
| `active-provider-list` | Ordered list used for collection            |
| `current-price`        | Final median price                          |
| `MAX_PRICE_AGE`        | Prevents stale price reads                  |
| `MIN_PRICE_PROVIDERS`  | Minimum providers required to compute price |
| `historical-prices`    | Tracks past prices on a per-block basis     |

**Public functions include:**

* `add-price-provider`
* `remove-price-provider`
* `submit-price`
* `get-current-price`
* `get-last-update-block`
* `get-provider-status`

---

### **2. Donation Module**

| Component              | Description                            |
| ---------------------- | -------------------------------------- |
| `causes`               | Created causes with goal and recipient |
| `donations`            | Tracks donor + cause contributions     |
| `donation-certificate` | NFT that proves donation               |
| `next-cause-id`        | Incrementing cause index               |
| `next-certificate-id`  | Incrementing NFT ID                    |

**Public functions:**

* `create-cause`
* `donate`
* `get-cause`
* `get-donation`
* `disburse-funds`
* `get-cause-donations`

---

## **📜 Flow Overview**

### **Price Aggregation**

1. Owner adds providers
2. Providers submit price
3. Contract collects all active provider prices
4. Ensures:

   * Enough providers exist
   * Price range is valid
   * Deviations are within limits
5. Computes the median (currently implemented using a min reducer placeholder)
6. Saves the new price

### **Donations**

1. Creator sets up a new cause
2. User donates STX to the cause
3. Contract:

   * Logs the donation
   * Updates total raised
   * Mints NFT certificate
4. Once target is met:

   * Recipient can call `disburse-funds`
   * Contract transfers total amount
   * Deletes the cause

---

## **⚠️ Error Codes**

| Code   | Meaning                          |
| ------ | -------------------------------- |
| `u100` | Not authorized                   |
| `u101` | Stale price                      |
| `u102` | Not enough providers             |
| `u103` | Price too low                    |
| `u104` | Price too high                   |
| `u105` | Price deviation too large        |
| `u106` | Zero price / no historical price |
| `u107` | Invalid block                    |
| `u108` | Provider already exists          |
| `u400` | Invalid donation amount          |
| `u402` | Target not reached               |
| `u403` | Not the recipient                |
| `u404` | Cause not found                  |

---
