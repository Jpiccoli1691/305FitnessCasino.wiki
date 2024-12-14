# UX Flow

## Purpose

Details the navigation and interaction patterns within Step Bet, showing the NavBar as the primary navigation method for main pages and the interconnection between frontend components and backend services.

## Navigation Structure

### Primary Navigation (NavBar)
* Account
* Home (Casino Games)
* LeaderBoard
* Challenges
* Vault

### Account Page Navigation
* Profile Page
* Manual Step Entry Page

### Home Page Navigation (Casino Games)
* Blackjack
* Plinko
* Mines

### Session Flow
* Start → Sign Up/Sign In → Account
* Home → User Feedback → End

## Component Integration

### Frontend Components
* **Authentication Flow**
    * Start → Sign Up/Sign In
    * Account access
    * Profile management

* **Activity Tracking**
    * Account → Step Entry
    * Token conversion system

* **Game Access**
    * Home (central hub)
    * Game interfaces:
        * Blackjack (web-hosted)
        * Plinko (web-hosted)
        * Mines (native)

### Backend Integration

#### Data Flow Paths
* **Authentication**
    * Firebase Authentication
    * Firebase Storage

* **Game Transactions**
    * Blackjack Cash Out function
    * Plinko Cash Out function
    * Vault Deposit function

* **Data Management**
    * Firestore Database interactions
    * User field updates
    * JSON data object exchanges

#### Hosting Services
* **GitHub Pages**
    * Web-based games
    * URL parameter handling
    * JSON data processing

* **Netlify**
    * Game hosting
    * State management
    * User interaction processing

## Screen Flow Diagram

![Step Bet Flow Diagram](images/flow_diagram.png)

[Back to Top](#ux-flow)