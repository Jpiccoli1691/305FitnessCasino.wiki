# Fitness Casino Wiki

## A. Overview

### Project Name:
**Step Bet**

### Purpose:
The Step Bet app is a gamified fitness platform that incentivizes physical activity by converting user activity data, like steps taken, into in-game tokens. These tokens allow users to play casino-style games, blending fitness goals with a fun, rewarding experience.

### Brief Description:
The app encourages fitness through risk, reward, and competition. Fitness Casino offers a unique approach to combining fitness and gaming.

### Main Features:
- **Token System**: Earn tokens based on physical activity to play games.
- **Casino Games**: Use tokens in games like Blackjack, Plinko, and Mines.
- **Community Challenges & Leaderboards**: Participate in challenges and compare scores.
- **Rewards & Customization**: Unlock ranks, titles, and a personal vault.
- **Analytics & A/B Testing**: Monitor user engagement and run retention experiments.

### Technologies Used:
- **Frontend**: Dart/Flutter, FlutterFlow
- **Backend**: Firebase (Firestore, Analytics, Cloud Functions), Github, Github Pages, Netlify
- **Integrations**: Games coded in Javascript, Svelte, Matter-js, Tailwind-CSS, HTML, CSS

---

## B. Architecture

### Purpose:
Outlines the app structure, covering frontend and backend components.

### Architecture Diagram:
_(Placeholder for Diagram)_

### Frontend Architecture:
- **Framework**: Flutter, developed through FlutterFlow
- **Main Components**:
  - **Home Screen**: Access leaderboards, challenges, and games
  - **Game Screens**: Blackjack, Plinko, and Mines with token betting
  - **Rewards Page**: Cosmetic items and luxury tax details
  - **Authentication**: Firebase Authentication for user management

### Backend Architecture:
- **Server**: Firebase, using Firestore for database management
- **Database**: Firestore, with collections for users, tokens, bets, leaderboards, and rewards
- **Third-Party Services**:
 - **Github, Github Pages, Netlify**: Hosts and stores game code and data.
 - **Firebase Analytics**: Tracks user interactions and custom events

---

## C. UX Flow

### Purpose:
Defines user experience and navigation to make fitness tracking intuitive and rewarding.

### Wireframes:
_(Placeholder for wireframe images of login, home, game, and rewards pages)_

### App Screen Flow:
_(Placeholder for flowchart detailing screen transitions)_

---

## D. Database Schema

### Purpose:
Describes the Firestore database setup for user data, challenges, tokens, and rewards.

### Database Diagram:
_(Placeholder for Database Diagram)_

### Collections and Documents:
- **Users**: User details, preferences, and activity data
- **Tokens**: Tracks tokens earned and spent
- **Challenges**: Daily, weekly, and monthly challenges
- **Leaderboards**: Weekly and monthly leaderboards for steps taken and tokens earned
- **Rewards**: Ranks/Titles, Vault Value

### Fields and Data Types:
- **Users**: { name: string, email: string, tokens: integer, activityStats: map }
- **Tokens**: { earned: integer, spent: integer }
- **Challenges**: { type: string, requirements: map, rewards: map }

### JSON Schema:
```json
{
  "Users": {
    "name": "string",
    "email": "string",
    "tokens": "integer",
    "activityStats": "map"
  },
  "Tokens": {
    "earned": "integer",
    "spent": "integer"
  }
}
```


## E. Metrics

### Purpose:
Tracks user engagement based on the HEART framework: Happiness, Engagement, Adoption, Retention, Task Success.

### Metrics Collection:
- **Happiness**: User feedback on challenges and app experience.
- **Engagement**: Frequency of visits and interactions.
- **Adoption**: Growth rate of new users.
- **Retention**: Retention rates via Firebase Analytics.
- **Task Success**: Challenge completion and reward redemption rates.

---

## F. API Documentation

### Purpose:
Documents API endpoints and cloud functions used in the app.



### Authentication:

---

## G. Backend Services

