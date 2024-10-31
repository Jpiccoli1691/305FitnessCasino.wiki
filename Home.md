# Fitness Casino Wiki

## A. Overview

### Project Name:
**Fitness Casino**

### Purpose:
The Fitness Casino app is a gamified fitness platform that incentivizes physical activity by converting user activity data, like calories burned, into in-game tokens. These tokens allow users to play casino-style games, blending fitness goals with a fun, rewarding experience.

### Brief Description:
The app encourages fitness through rewards, competition, and customization. By integrating with third-party apps like Strava to sync fitness data, Fitness Casino offers a unique approach to combining fitness and gaming.

### Main Features:
- **Token System**: Earn tokens based on physical activity to play games.
- **Casino Games**: Use tokens in games like Blackjack.
- **Community Challenges & Leaderboards**: Participate in challenges and compare scores.
- **Rewards & Customization**: Customize an avatar and a personal vault; luxury tax for high-value items.
- **Analytics & A/B Testing**: Monitor user engagement and run retention experiments.

### Technologies Used:
- **Frontend**: Dart/Flutter, FlutterFlow
- **Backend**: Firebase (Firestore, Analytics, Cloud Functions)
- **Integrations**: Strava API for fitness data syncing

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
  - **Game Screens**: Blackjack with token betting
  - **Rewards Page**: Cosmetic items and luxury tax details
  - **Authentication**: Firebase Authentication for user management

### Backend Architecture:
- **Server**: Firebase, using Firestore for database management
- **Database**: Firestore, with collections for users, tokens, challenges, leaderboards, and rewards
- **Third-Party Services**:
  - **Strava API**: Syncs fitness data like calories burned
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
- **Leaderboards**: Weekly and monthly leaderboards for calories burned and tokens earned
- **Rewards**: Customization options and purchased items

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

### API Endpoints:
- **Strava API Integration**: Syncs activity data (calories burned, distance).
- **Cloud Functions**:
  - `syncActivityData()`: Syncs fitness data from Strava.
  - `calculateRewards()`: Converts calories burned into tokens.

### Request and Response Formats:
- **Strava API** (GET): `/strava/activities`  
  Request: `{ headers: { "Authorization": "Bearer [token]" } }`  
  Response: `{ "calories": "integer", "distance": "integer" }`

### Authentication:
OAuth 2.0 for Strava integration, managed through Firebase Authentication.

---

## G. Backend Services

### Purpose:
Details backend services for authentication, cloud functions, and analytics.

### Authentication:
- **Method**: Email/Password and Google Authentication via Firebase.
- **Custom Rules**: Access restrictions based on user roles.

### Cloud Functions:
- `syncActivityData()`: Triggered daily to update user stats.
- `calculateRewards()`: Converts synced data into tokens.
- `applyLuxuryTax()`: Applies periodic tax on high-value items.

### Database Security:
Firestore rules limit read/write permissions based on roles.

### Metrics/Analytics:
Custom Firebase Analytics events track user interactions with challenges and rewards.

### Remote Configuration:
Used for A/B testing configurations, like toggling leaderboard features.