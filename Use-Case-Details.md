### *Use Case Scenarios for the Online Air Ticket Booking System*

---

### *1. Use Case: Homepage (Sign Up, Log In/Log Out)*

#### *Actors*: User (Traveler, Admin), System

#### *Scenario (Sign Up)*:
1. The user opens the website.
2. The user selects the "Sign Up" option on the homepage.
3. The system displays a sign-up form.
4. The user enters their details (e.g., name, email, username, password).
5. The user submits the form.
6. The system validates the input (checks for duplicate email/username).
7. If validation succeeds, the system creates the user account.
8. The system sends a confirmation email to the user.
9. The user is logged into the system and directed to their profile/dashboard.

*Preconditions*: 
- User has access to the website.
- User has not yet registered.

*Postconditions*: 
- A new user account is created.
- The user is logged in and can access the system.

*Exceptions*: 
- If the email or username is already registered, the system displays an error message prompting the user to choose a different one.

---

#### *Scenario (Log In)*:
1. The user opens the website.
2. The user selects the "Log In" option.
3. The system displays a login form.
4. The user enters their credentials (email/username and password).
5. The user submits the form.
6. The system validates the credentials.
7. If validation is successful, the user is logged into the system and directed to their dashboard.

*Preconditions*: 
- The user has an existing account.
- The user knows their login credentials.

*Postconditions*: 
- The user is logged in and can access the system.

*Exceptions*: 
- If credentials are incorrect, the system displays an error message prompting the user to try again.

---

#### *Scenario (Log Out)*:
1. The user selects the "Log Out" option from the dashboard or navigation bar.
2. The system logs the user out and redirects them to the homepage.

*Preconditions*: 
- The user is logged in.

*Postconditions*: 
- The user is logged out of the system and redirected to the homepage.

*Exceptions*: 
- If the user is not logged in, the system prevents log out and displays an error.

---

### *2. Use Case: Dashboard*

#### *Actors*: Registered User (Traveler), System

#### *Scenario*:
1. The user logs into their account.
2. The user is directed to their personalized dashboard.
3. The dashboard displays the following information:
   - User's account details (name, email, etc.)
   - Upcoming bookings (flight details)
   - Past bookings (history)
   - Option to manage personal settings (change password, update profile)
4. The user can interact with the dashboard to:
   - View or modify booking details.
   - Access available flight schedules and make new bookings.
   - View or modify user account information.

*Preconditions*: 
- The user must be logged in.

*Postconditions*: 
- The user can view and modify their account details and bookings.

*Exceptions*: 
- If the user is not logged in, they cannot access the dashboard.

---

### *3. Use Case: Flight Schedule*

#### *Actors*: User (Traveler), System

#### *Scenario*:
1. The user opens the "Flight Schedule" page.
2. The user selects their departure and destination city, along with preferred travel dates.
3. The system displays available flights based on the search criteria.
4. The user can sort and filter flights (e.g., by price, time).
5. The user can view detailed information for each flight, such as flight number, departure/arrival times, and seat availability.

*Preconditions*: 
- The user is logged in.
- Flight data is available in the system.

*Postconditions*: 
- The user can view available flights and choose one for booking.

*Exceptions*: 
- If no flights are available for the selected dates, the system will inform the user accordingly.

---

### *4. Use Case: Booking*

#### *Actors*: User (Traveler), System

#### *Scenario*:
1. The user selects a flight from the available options.
2. The user chooses a seat class (economy, business, first class).
3. The user enters passenger details (e.g., passport number, contact information).
4. The user proceeds to payment.
5. The system integrates with a payment gateway to process the payment.
6. Once payment is successful, the system sends a booking confirmation email to the user.
7. The user is redirected to their booking confirmation page.

*Preconditions*: 
- The user is logged in.
- The user has selected a flight.

*Postconditions*: 
- A booking is made, and the user receives a confirmation email.

*Exceptions*: 
- If payment fails, the system prompts the user to try again or use a different payment method.

---

### *5. Use Case: Cancel Booking*

#### *Actors*: User (Traveler), System

#### *Scenario*:
1. The user logs into their account.
2. The user navigates to their bookings page.
3. The user selects the booking they want to cancel.
4. The user confirms cancellation.
5. The system processes the cancellation.
6. The system updates the user's booking status and sends a cancellation confirmation email.

*Preconditions*: 
- The user is logged in.
- The user has an existing booking.

*Postconditions*: 
- The booking is canceled, and the user receives a confirmation email.

*Exceptions*: 
- If the booking cannot be canceled (e.g., due to airline policies), the system will inform the user with an appropriate message.

---

### *6. Use Case: View Flight*

#### *Actors*: User (Traveler), System

#### *Scenario*:
1. The user opens the "View Flight" page.
2. The user enters their flight number or search criteria (e.g., destination, date).
3. The system retrieves and displays flight details, including:
   - Flight number
   - Departure and arrival times
   - Status (on-time, delayed, canceled)
   - Seat availability

*Preconditions*: 
- The user is logged in (optional for some views).
- Flight data is available in the system.

*Postconditions*: 
- The user can view flight status and seat availability.

*Exceptions*: 
- If flight data is unavailable, the system will notify the user.

---

### *7. Use Case: Change Flight*

#### *Actors*: User (Traveler), System

#### *Scenario*:
1. The user logs into their account.
2. The user navigates to their booking details page.
3. The user selects the "Change Flight" option.
4. The user chooses a new flight from available options.
5. The system updates the booking with the new flight details.
6. The system sends a confirmation email with the updated booking information.

*Preconditions*: 
- The user is logged in.
- The user has an existing booking.

*Postconditions*: 
- The user's booking is updated with the new flight.

*Exceptions*: 
- If the change is not possible (e.g., due to airline policies), the system will inform the user.

---

### *8. Use Case: Delete Flight*

#### *Actors*: Admin, System

#### *Scenario*:
1. The admin logs into the admin panel.
2. The admin navigates to the "Manage Flights" section.
3. The admin selects a flight to delete.
4. The admin confirms the deletion.
5. The system removes the flight from the available options and updates the database.

*Preconditions*: 
- The admin is logged into the system.

*Postconditions*: 
- The selected flight is deleted from the system.

*Exceptions*: 
- If the flight cannot be deleted (e.g., due to existing bookings), the system will inform the admin.

---

### *Conclusion*
The *Online Air Ticket Booking System* includes all the core functionalities required for users to search, book, manage, and cancel flights, as well as for administrators to manage flight schedules and user data. Each use case scenario outlines the specific steps and conditions for performing tasks in the system, ensuring that the system's requirements are met while providing a seamless experience for both users and administrators.

These use cases will serve as the foundation for further development and testing of the system, ensuring that all necessary features are implemented and functional.