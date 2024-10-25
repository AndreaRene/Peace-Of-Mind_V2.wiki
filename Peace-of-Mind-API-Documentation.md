# Peace of Mind API Documentation 

## Overview 

Peace of Mind is a web application designed to help users express their feelings and support one another through a safe and anonymous platform. Users can share their thoughts, provide comfort, and connect with others, all while maintaining their privacy. The app’s intuitive design ensures that everyone can engage and benefit from its features on any internet-connected device. 

## Key Features of Peace of Mind 

- Anonymous Feelings Posts: Create and share posts called “Feelings” that others can read. Each post is made with a randomly generated name, allowing you to express yourself freely without revealing your identity. 
- Supportive Comments: Comment on other users’ Feelings to provide emotional comfort and support to those in need. 
- Dashboard Tracking: Keep track of how many Hugs your Feelings have received and view a running total on your personal Dashboard (planned for future updates). This feature will allow you to see how your posts resonate with others. 
- Responsive Design: Enjoy using Peace of Mind on all your internet-connected devices. The app is built with a fully responsive framework, making it accessible anywhere and anytime. 

## API Endpoints 

Below are the main features of the Peace of Mind app, explained in a simple way: 

1. **User Authentication** 

    - Sign Up: Create an account to start posting and interacting. 
        - Endpoint: /api/users/signup 
        - How It Works: Fill in your details (like name and email) to create an account. 

    - Log In: Access your account with your credentials. 
        - Endpoint: /api/users/login 
        - How It Works: Enter your email and password to log in. 

2. **Feelings Posts** 

    - Create Feelings: Make a new post to share your thoughts. 
        - Endpoint: /api/feelings 
        - How It Works: Submit your Feeling, and it will be published anonymously with a randomly generated name. 

    - Get All Feelings: View a list of all Feelings posted by users. 
    - Endpoint: /api/feelings 
    - How It Works: Fetches all Feelings for you to read and engage with. 

3. **Comments** 

    - Comment on Feelings: Provide support by commenting on others’ Feelings. 
        - Endpoint: /api/feelings/:id/comments 
        - How It Works: Submit a comment on a specific Feeling to offer comfort and encouragement. 

4. **Hugs (Future Update)** 

    - Get Hugs Count: Check how many Hugs your Feelings have received. 
        - Endpoint: /api/feelings/:id/hugs/count 
        - How It Works: Retrieves the total number of Hugs received by a specific Feeling (feature currently in development for future updates). 

5. **User Dashboard** 

    - Get Dashboard Data: Access your personal Dashboard to view your Feelings and Hugs count (for future updates). 
        - Endpoint: /api/dashboard 
        - How It Works: Fetches data for your personal Dashboard, including your posts and Hugs received (showing the current Hugs count in the code). 

## How to Use the Peace of Mind App 

1. Create an Account: Sign up to start posting and supporting others. 

2. Post Your Feelings: Share your thoughts anonymously to express yourself. 

3. Engage with Others: Read Feelings from other users, comment to provide support, and check the Hugs count for your posts (coming soon). 

4. Track Your Impact: Use your Dashboard to see how many Hugs your posts receive and reflect on your interactions (coming soon). 

5. Access Anytime, Anywhere: Use the app on any device with internet access for on-the-go support. 

## Conclusion 

The Peace of Mind app is designed to provide a safe space for emotional expression and connection. By using this API, users can share their feelings, support one another, and foster a caring community. Whether at home or on the go, Peace of Mind is always there to help you navigate your mental well-being journey. 