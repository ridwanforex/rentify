# Rentify: Decentralized Rental & Escrow Platform

## Overview

Rentify is a decentralized rental and escrow platform built on the Stacks blockchain. It enables users to safely rent items with blockchain-backed escrow, dispute resolution through DAO governance, and a reputation system that incentivizes honest behavior.

## Features

###  Item Listing & Management
- Users can list items for rent with a daily rate
- Owners can update item availability
- Automatic tracking of rental status

###  Escrow-Based Payments
- Funds are locked in escrow during rental period
- Automatic fund release to item owner upon successful return
- Protection against fraud with time-locked transfers

###  Rental Workflow
1. Renter selects an item and specifies rental duration
2. Funds are transferred to contract escrow
3. Item marked as unavailable
4. Upon return, funds released to owner
5. Both parties receive reputation rewards

###  DAO-Based Dispute Resolution
- Staked DAO members vote on contested rentals
- Voting power weighted by reputation score
- Democratic arbitration of disputes
- Reputation penalties for fraudulent parties

###  Reputation System
- Users earn +5 reputation points for completed rentals
- Reputation increases voting power in DAO
- Penalties applied for disputed outcomes (-5 reputation)
- Rewards for winning disputes (+10 reputation)
- Transparent history of user behavior

###  DAO Staking
- Members can stake STX to participate in governance
- Stake amount converted to voting power (reputation/100)
- Required to vote on disputes

## Smart Contract Functions

### Listing Management
- `list-item(name, daily-rate)` - Create new rental listing
- `update-availability(item-id, status)` - Toggle availability

### Rental Operations
- `rent-item(item-id, days)` - Book an item for N days
- `return-item(item-id)` - Return item and release escrow funds

### Dispute Handling
- `raise-dispute(item-id)` - Initiate dispute resolution
- `vote-dispute(item-id, vote-for-owner)` - Cast weighted vote
- `resolve-dispute(item-id)` - Finalize dispute and distribute funds

### DAO Participation
- `stake(amount)` - Stake STX for governance rights

### Data Queries
- `get-reputation(user)` - Check user's reputation score

## Data Structures

| Map | Purpose |
|-----|---------|
| `items` | Stores rental listings with owner and pricing |
| `rentals` | Tracks active and completed rentals |
| `users` | Maintains user reputation and rental history |
| `dao-stakes` | Records DAO member stakes and voting power |
| `disputes` | Manages dispute votes and resolution status |

## Error Codes

| Code | Meaning |
|------|---------|
| u100 | Not the item owner |
| u101 | Item not currently rented |
| u102 | Not authorized for this action |
| u103 | Invalid rental duration |
| u104 | Item already rented |
| u105 | Dispute is open/unresolved |

## Use Cases

- **Equipment Rental**: Rent tools, cameras, sports gear
- **Real Estate**: Short-term property rentals
- **Vehicle Sharing**: Peer-to-peer car rental
- **Fashion**: Designer clothing and accessory rental
- **Gaming**: Game console and accessories rental

## Security Features

 Escrow-based fund protection  
 Reputation-weighted voting  
 Multi-signature dispute resolution  
 Immutable rental history  
 Transparent fee structure  

## Future Enhancements

- Insurance pooling for high-value items
- Time-weighted reputation decay
- Rental marketplace with search/filtering
- Multi-token support (USDC, other STX-based tokens)
- NFT integration for rare item certification
- Subscription-based rental plans

---

**Deployed on**: Stacks Blockchain  
**Language**: Clarity  
**License**: MIT
