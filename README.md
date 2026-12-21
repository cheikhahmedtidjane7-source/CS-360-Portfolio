# CS 360 – Mobile Application Development

## WeightTrack Application

### Project Overview and User Needs

The purpose of my project was to develop a functional Android weight-tracking application that allows users to record their daily weight, review historical records, establish personal weight goals, and receive SMS notifications when they reach their goals. The application was designed to address the needs of individuals who want a simple and organized way to monitor their progress. Its primary requirements included user authentication, persistent SQLite storage, CRUD operations, and optional SMS notifications.

### User-Centered UI Design

My application included five main screens: login and registration, weight history dashboard, weight entry and editing, goal weight settings, and SMS notification settings. I focused on visual hierarchy, consistent colors, descriptive labels, intuitive navigation, and simplicity. I also included password masking, input validation, and confirmation prompts for deleting records.

These designs were successful because they organized information logically and allowed users to complete essential tasks without unnecessary complexity. Additionally, making SMS notifications optional ensured that users could continue using the application regardless of their permission preferences.

### Coding and Development Approach

I approached development incrementally by dividing the application into smaller functional components. I implemented authentication, database operations, and SMS notifications separately, testing each feature before moving forward. I also used separate Java classes to organize database management, password hashing, notification functionality, and user interface interactions.

This approach improved code readability, maintainability, and troubleshooting. In future development projects, I can apply these strategies by using modular programming, descriptive naming conventions, and incremental testing to reduce errors and simplify maintenance.

### Testing and Functionality

I tested my application using the Android Emulator in Android Studio. My testing included creating accounts, verifying login credentials, adding and editing weight records, deleting entries, checking database persistence, and testing SMS permission settings.

Testing was particularly important because it helped identify issues that were not immediately apparent when reviewing the source code. For example, I initially encountered authentication difficulties related to account creation and password requirements. Testing helped me resolve these issues and confirm that users could successfully register and log in. This process reinforced the importance of validating both expected and unexpected user interactions.

### Innovation and Overcoming Challenges

One challenge I encountered was integrating SMS notifications without making them a requirement for using the application. I addressed this challenge by implementing conditional permission checks and allowing users to enable or disable SMS notifications independently of the weight-tracking features.

I also incorporated support for both weight-gain and weight-loss goals, allowing the notification logic to respond appropriately to different personal objectives. These solutions helped make the application more flexible, reliable, and user-centered.

### Demonstration of Knowledge and Skills

I was particularly successful in implementing the SQLite database and connecting it to the application's user interface. This component demonstrated my ability to create persistent storage, manage relationships between database tables, implement CRUD operations, and associate records with individual user accounts.

Overall, this project strengthened my understanding of the complete mobile application development lifecycle and demonstrated my ability to combine programming, database management, user-centered design, and software testing to create a functional Android application.

### Technologies Used

- Java
- XML
- Android Studio
- SQLite
- Android SMS Permission Management
- Gradle
- Android Emulator
