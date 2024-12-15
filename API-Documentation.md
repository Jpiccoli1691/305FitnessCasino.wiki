# Backend Services

## Cloud Functions Documentation

### Purpose
Details the Firebase Cloud Functions used in Step Bet for managing game transactions, token balances, and vault updates.

## **handleCashOutPlinko Function**
**Purpose**: Processes token cashout from Plinko game and updates user statistics

**Request Format**:
```javascript
{
    "uid": "string",         // User ID
    "finalBalance": number,  // Final token balance
    "betsPlaced": number,   // Number of bets made
    "totalBetAmount": number // Total amount bet
}
```

#### Operation:

* Updates user's token count
* Marks Plinko cashout status
* Updates betting statistics
* Implements CORS for web game integration

#### Error Handling:

* Validates required parameters
* Returns 500 status on processing failure

## **handleCashout (Blackjack) Function**
Purpose: Processes token cashout from Blackjack game and updates user statistics
Request Format:
```javascript
{
    "uid": "string",         // User ID
    "finalBalance": number,  // Final token balance
    "betsPlaced": number,   // Number of bets made
    "totalBetAmount": number // Total amount bet
}
```

### Operation:

* Updates user's token count
* Marks Blackjack cashout status
* Updates betting statistics
* Implements CORS for web game integration

#### Error Handling:

* Validates required parameters
* Returns 500 status on processing failure

## **updateUserVault Function**
Purpose: Updates user's vault value and token balance
Request Format:

```javascript 
{
    "uid": "string",         // User ID
    "finalBalance": number,  // Updated token balance
    "vaultValue": number    // New vault value
}
```

#### Operation:

* Updates user's token balance
* Updates vault value
* Implements CORS for web integration
* Includes detailed logging

#### Error Handling:

* Validates required parameters
* Logs detailed error information
* Returns 500 status on processing failure

### Common Features
#### Security

* All functions implement CORS protection
* Required parameter validation
* Firebase Authentication integration

### Response Format
```javascript 
// Success
{
    "success": true
}

// Error
{
    "error": "error message"
}
Error Codes

200: Success
500: Processing Error
```