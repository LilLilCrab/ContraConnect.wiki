# Metrics Description HEART Framework

The **HEART** framework is a set of metrics designed to measure user experience (UX) and the overall success of a product. Introduced by Google, it provides structure and clarity for evaluating both qualitative and quantitative aspects of product usage. The framework focuses on five key areas: **Happiness, Engagement, Adoption, Retention, and Task Success**.

## Happiness 
Measures user satisfaction, attitudes, and perceived value of the product.
### Key Metrics:
- **Net Promoter Score (NPS)**: How likely will the user recommend the app to others.
- **Customer Satisfaction (CSAT)**: How satisfied are the users with their overall experience.
### Metrics Collection:
- **NPS**: : Collected through the survey, we received an NPS score of 6/10, indicating moderate satisfaction. Feedback suggests users appreciate the core functionality but expect improvements in usability and feature completeness. These insights will guide future iterations.
- **CSAT**: Collected through the survey where the user rates their experience on a scale from 1 to 5. The score is calculated by dividing the number of satisfied users by the total responses and multiply by 100.

## Engagement 
Measures how frequently and intensely users interact with the product. 
### Key Metrics:
- **Daily Active Users (DAU)**: The number of unique users who interact with the app daily.
### Metrics Collection:
- **DAU**: Collected via Firebase Authentication under the usage tab, which displays daily active users.

## Adoption
Tracks how many new users start using the product or specific feature.
### Key Metrics:  
- **Registration Rate**: The percentage of users who completed the registration/sign-up process compared to those who visit the registration page. 
- **Click-through Rate (CTR)**: The percentage of users who clicked through the app's screen to the "GOLDEN PATH".
### Metrics Collection:
- **Registration Rate**: Collected via Google Analytics.
- **CTR**: Collected using custom events to measure the number of clicks on the "GOLDEN PATH" screen.

## Retention
Measures how well the product keeps the users engaged overtime. 
### Key Metrics:
- **Retention Rate (e.g., Day 1, Day 7, and Day 30)**: The percentage of users who continued to use the app over a specific amount of time. 
- **Last Logged In**: The time elapsed since the user last logged in to the app, helps track user engagement frequency. 
### Metrics Collection:
- **Retention Rate**: Collected via Firebase Analytics.
- **Time from Last Login**: Measured through Firebase.

## Task Success

Measures how well users are able to complete tasks and achieve their goals.

## Key Metrics:
- **Goal Completion Rate**: The percentage of users who successfully complete their goals within the app.
## Metrics Collection:
- **Goal Completion Rate**: Collected via custom events set up in Firebase Analytics.




