# Tiebreaker - GitHub Wiki

---

## Overview
**App Name:** Tiebreaker  
**Tagline:** Don't know where to eat? Let Tiebreaker decide.  

**Description:**  
Whenever you're out with a group of friends, you probably face the problem of not knowing where to eat. You keep going back and forth and never end up deciding properly. Tiebreaker solves that by giving you the best restaurant in the area for your specific group. You create a group, the other members join, each of you set your specific preferences, and with its filtering algorithm, it gives you the best matching restaurant taking in all the answers given by all individuals.

**Key Features:**  
- Group Creation and Inviting Members Through a Group Code  
- Full User Authentication and User Profile Customization  
- Cuisine, Atmosphere, Vibe, Budget, Alcohol, Entertainment, Dessert Quiz Questions  
- Roulette Animations  
- Badges that motivate users in regards to gamification  

**Target Audience:**  
Anyone who goes out with friends for dining and experiences the frustration of struggling to decide where to dine.  

*Screenshot: (Add homepage/dashboard screenshot)*  
![LandingPage](https://github.com/user-attachments/assets/0456a4cb-956a-457e-b536-d624662da548 =250x250)
![HomePage](https://github.com/user-attachments/assets/89083117-0fbb-425a-8b86-5019939a5bc9 =250x25)

---


## Getting Started
**Sign Up Process:**  
1. Open the landing page and click on the "Get Started" button.  
2. This redirects to the Sign-Up page.  
3. Input your email and password.  
4. Receive a verification code in your email and verify your account.  
5. You're in!  

**Log In Process:**  
1. Click on the "Already Have an Account? Sign In" button.  
2. Enter your email and password.  
3. Access your account.  

**System Requirements:**  
- OS: Compatible with most operating systems.  
- Platform: Mobile responsive design, but can also be accessed on desktops.  
- Browser: Runs exclusively on browsers for now.  

*Screenshot: (Add sign-up/sign-in flow screenshot)*  

---

## Features
### Group Creation and Joining
- Create a group as a leader and invite members through a group code.  
- Group members can join by entering the group code.  

### Personalized Quiz and Preferences
- Quiz covers preferences like cuisine, vibe, atmosphere, budget, and more.  
- Results from each member are aggregated to find the best restaurant match.  

### Gamification with Badges
- Users receive badges for engagement and completing group activities.  

### Roulette Animation for Results
- Fun roulette animations display the selected restaurant, enhancing user engagement.  

*Scre

enshot: (Add screenshots of group creation, quiz, and roulette animation)*  

---

## How It Works
### As a Group Leader
1. Open Tiebreaker and sign in or sign up.  
2. Create a group and copy the group code.  
3. Share the code with friends.  
4. Press "Make Your Choices" to take the preference quiz.  
5. Wait for group members to complete their quizzes.  
6. Press "Generate" to find the best-matching restaurant.  
7. View restaurant details, including website, number, directions, and photos.  

### As a Group Member
1. Open Tiebreaker and sign in or sign up.  
2. Join a group by entering the group code.  
3. Complete the preference quiz.  
4. Wait for the leader to generate the restaurant.  
5. View the selected restaurant.  

*Screenshot: (Add screenshots of group leader and member flows)*  

---

## Pricing
- **Completely free for users** at the moment.  
- Future plans include charging restaurants for sponsorship and promotions.  

---

## API Documentation and Technical Stack
- **Frontend:** React + Shadcn component library.  
- **Backend:** Node.js  
- **Database and Auth:** Supabase  
- **Deployment:** Vercel (2 environments)  
- **Monitoring:** Amplitude  
- **Restaurant Data API:** Google API integration to fetch restaurant details.  
- **CI Pipeline:** GitHub Actions  

**Bug Reporting:**  
- Use the integrated Intercom setup available within the app.  

---

## Troubleshooting and FAQs
- **Common Errors:**  
  - Verification email not received? Check spam or request a new code.  
  - Group code invalid? Ensure the code is correctly copied.  
- **How to Report Bugs:** Through the Intercom feature available within the app.  

---

## Contribution
Currently, external contributions are **not available**.  

---

## About
We are the Tiebreaker Team, participating in the R&D course at KU Leuven Group T, during our Master's year in Electronics and ICT Engineering. Our goal was to build a SaaS application from the ground up.

**Team Members:**  
- **Nazar:** Team Leader + UX Designer  
- **Fadi:** Frontend Developer  
- **Dele:** Frontend Developer  
- **Adelin:** Backend Developer  
- **Ezzi:** Backend Developer  
- **Jas:** Testing and Extra Functionality  

*Screenshot: (Add team photo)*  

---

