# Backend Services

Detail the configuration and usage of various services integrated into Step Bet.

## Authentication

### Configuration
* Firebase Authentication implementation
* Email/password authentication method
* User session management
* Secure token handling

### Usage
* User registration and login
* Session persistence
* Secure route protection
* Profile data management

## Cloud Functions

### handleCashOutPlinko
* Processes Plinko game cashouts
* Updates user token balance
* Records betting statistics
* CORS enabled for web integration

### handleCashout (Blackjack)
* Manages Blackjack game cashouts
* Updates user token balance
* Tracks betting history
* CORS enabled for web integration

### updateUserVault
* Handles vault deposits
* Updates token balances
* Manages vault values
* Includes error logging

## Database Security

### Security Rules
* User-level data protection
* Write validation
* Read access control
* Authentication requirements

## Metrics/Analytics

### Firebase Analytics Integration
* User activity tracking
* Game performance monitoring
* Feature usage statistics
* Error rate tracking

### Web Hosting
* GitHub Pages Configuration for Blackjack and Vault
* Netlify Configuration for Plinko
* CORS Configuration

### Data Collection
* Step conversion tracking
* Game participation rates
* Token transaction monitoring
* User engagement metrics

[Back to Top](#backend-services)