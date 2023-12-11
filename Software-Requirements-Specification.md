# 1. Introduction

## 1. 1. Purpose
The purpose of this document is to provide a comprehensive overview of the requirements for the development of the FOODFULL-WASTELESS platform. This platform aims to address the global issue of food waste by connecting donors with those in need through a user-friendly and technologically advanced system.

## 1. 2. Scope of Project
The scope of the project includes the development of a web and mobile platform that facilitates the donation, matching, and distribution of surplus food. The platform will utilize machine learning algorithms, predictive analytics, and advanced technologies to create an efficient and personalized system.

## 1. 3. Glossary


# 2. Overall Description

## 2. 1. Product Perspective
### 2. 1. 1. Vision:
FOODMAX-WASTEMIN envisions a world where surplus food is efficiently channeled to those in need, fostering sustainability, fairness, and inclusivity in our global food ecosystem. Our platform is dedicated to reducing food waste, addressing hunger, and contributing to a better world for all.

### 2. 1. 2. Purpose:
FOODMAX-WASTEMIN serves as a dynamic and inclusive platform, acting as a central hub for donors and recipients. By leveraging cutting-edge mobile and web technologies, the platform empowers a diverse range of donors—farmers, manufacturers, food service companies, and retailers—to easily share information about surplus food. Simultaneously, it provides a user-friendly interface for recipients, facilitating seamless access to the food they require.

### 2. 1. 3. Features and Functionality:
* Language and Filter Options:
The platform will support multiple languages and provide filters for users to refine food donation searches.

* Machine Learning Matching:
ML can intelligently match donors and recipients based on their preferences and locations. By analyzing user behavior and donation history, the system optimizes donors and recipients, ensuring effective and relevant food distribution. Machine learning models can predict when surplus food might be available by analyzing historical data and patterns. This enables better planning and distribution of resources, ensuring that donations are distributed effectively.
The system optimizes the timing of reminders based on your past interactions and behavior, ensuring that reminders are personalized to enhance your engagement. Our Notifications and Reminders feature leverages machine learning to personalize every interaction.

* Notifications and Reminders:
Receive instant updates on new donations, confirmations for your reservations, and friendly reminders for pick-ups. Stay connected to the community and ensure you never miss an opportunity to contribute or receive. It's our way of making sure your journey with us is seamless, efficient, and always on your radar.

* Rating and Feedback System:
Rating and Feedback System allows users to provide valuable input on donors and recipients. Share your experiences, rate contributions, and contribute to a transparent, collaborative environment. Your feedback is not just a comment; it's a catalyst for positive change within our shared commitment to minimize food waste by making Food providers trustable.

* Rewarding System:
Users will earn badges based on meaningful contributions, moving beyond purchase count to recognize positive actions. Achievements may include titles like "Sustainable Shopper," "Community Champion," or "Zero-Waste Warrior." Users receive personalized notifications when they achieve a new badge, adding a sense of accomplishment and recognition to their efforts. This notification highlights their positive impact on the FOODMAX-WASTEMIN community.

* Admin Dashboard:
Admin Dashboard is the hub for administrators, offering instant insights into food donations and utilization. With real-time reports and analytics, administrators can make informed decisions, ensuring that every action taken resonates with our mission to minimize food waste. It's more than a tool—it's the pulse of positive change within our community.

* Security and Privacy:
Our platform employs secure authentication to ensure that only authorized users access their accounts, safeguarding your personal information. Additionally, stringent data protection measures are in place to shield your details from unauthorized access. Trust that your food journey with us is not only about minimizing waste but also about ensuring your information is handled with the utmost care and security.


### 2. 1. 4. Commitment to Impact:
FOODMAX-WASTEMIN is committed to reducing food waste, enhancing food security, and improving nutrition for those with limited income. Through technological innovation and data-driven solutions, we aim to combat malnutrition, hunger, and food insecurity, fostering a sustainable and fair food ecosystem for a better world.

With FOODMAX-WASTEMIN, we aspire to create a future where surplus food becomes a lifeline for those in need, making positive contributions to social, economic, and environmental well-being.

## 2. 2. User Characteristic
* Administrator and Technical Support Staff: These individuals wear dual hats, serving as Administrators. Guiding stewards overseeing system integrity and tech enablers resolving issues, are the force behind our platform's excellence. Their combined efforts create a reliable, user-friendly space, ensuring a trustworthy environment for seamless user contributions.

* General User: Conscientious and environmentally aware individual who actively contributes to the platform's mission of minimizing food waste. 
This user is committed to making a positive impact by adopting a two-fold approach: purchasing on-sale items and making donations. 

* Food Provider: Food Providers, including farmers, manufacturers, food service companies, retailers, and donors. Farmers supply fresh, locally sourced produce, while manufacturers and food service companies offer culinary diversity. Retailers bring accessible variety and contribute generously to address food insecurity. Together, they form a dynamic ecosystem, submitting listings that not only provide users with diverse choices but also align with our mission to minimize food waste and foster a sustainable, community-driven approach to food consumption.

* Volunteer: These users generously contribute their time to participate in crucial food distribution and collection efforts. Their commitment ensures surplus food reaches those in need, making them pivotal in our mission to minimize food waste and create a compassionate and interconnected community.

* Donor: Donors play a philanthropic role by contributing surplus or excess food items to those in need. Whether it's unsold goods, close-to-expiration products, or generous donations, their listings help address food insecurity and promote a sense of social responsibility. Donors embody the platform's mission to minimize food waste and make a positive impact on communities.

* Recipients: These individuals, families, and organizations receive nourishment through surplus food donations facilitated by our dedicated Food Providers and Volunteers. By embracing the support of the community, recipients play an essential role in the shared mission of minimizing food waste.


# 3. Requirements Specification

## 3. 1. Interface Requirements

### 3. 1. 1. User Interfaces
A clear dashboard outlining the food contributions and alerts that are accessible is displayed when the user interface opens. Users create custom profiles by entering their nutritional needs, volunteer interests, and preferences. Filtering by kind, amount, location, and expiration date, they browse food offerings.

Users request food, and donors receive alerts for confirmation. Expiration dates, handling directions, and storage information are all included in the safety precautions for each listing. Users receive notifications about new donations, confirmations, and collection times along with helpful reminders to help them remember not to miss any pickups.
  
Opportunities for volunteering are displayed in sections, and accessibility is guaranteed with language choices. By rating givers and receivers, users encourage accountability and confidence. In order to facilitate simple navigation and active engagement in decreasing food waste and helping those in need, our interface strives for an intuitive experience.

### 3. 1. 2. Hardware Interfaces

* Web servers:
In order to make the platform available online, it will be housed on web servers. Indicate any particular needs you may have for the server, including the kind of server (Apache, Nginx, etc.), the hardware requirements, and the hosting services.

* Database Servers:
A database will be used by the platform to hold user data, information about food donations, and other pertinent information. Indicate the server requirements as well as the database management system (such as PostgreSQL or MySQL).

* Mobile Devices:
Mobile devices (tablets and smartphones) will be used by users to access the platform. Make sure the design is responsive for a range of screen sizes and resolutions, and specify the compatibility requirements.

* Desktop Computers:
Additionally, users using desktop or laptop computers can use the site. Indicate what hardware is needed for various computer systems to function at their best.

* GPS (location services):
For geolocation functionality, the platform might make use of location services. Indicate whether mobile device GPS modules are compatible with it, as well as any special needs for precise location monitoring.

* Payment Processing Devices:
Indicate if a feature that allows for donations or financial transactions is compatible with online payment gateways or card readers.

### 3. 1. 3. Software Interfaces
Our food-sharing platform's software interface provides a convenient online and mobile application experience. Users may design unique profiles that include information about their dietary requirements, interests in volunteering, and preferences. Food donations are listed by donors with information on the amount, location, shelf life, and expiration dates. Based on their requirements, recipients may quickly browse and sort among the food offerings that are accessible.

The platform makes sure that every listing is safe by clearly showing handling instructions, expiration dates, and food safety rules. Food may be requested by recipients and donors alike, allowing for safe and effective distribution. Donors are notified when requests are made.

Notifications on new donations, confirmations of reservations, and pickup times are sent to users. Reminders for scheduled pickups keep the redistribution process running smoothly. Additionally, the website provides volunteer opportunities to promote community participation in food distribution initiatives.
The platform offers a variety of language options to serve a wide range of users. By allowing users to review and comment on contributors and recipients, the community is encouraged to participate responsibly and confidence is fostered.
To combat food waste and vulnerability, this interface seeks to establish a feeling of community responsibility by providing a safe, effective, and engaging platform that links donors and beneficiaries.

## 3. 2. Functional Requirements
* User Authentication and Creating Profiles:
Users could create accounts with personal information.
Donors (farmers, manufacturers, food service companies, retailers) shall have separate profiles.
Users shall set preferences and dietary restrictions in their profiles.

* Food Posting:
Food providers shall post information on available food, including quantity, geolocation, distance, shelf life, and expiration date.
Donors shall specify if the food is available for donation at a supermarket through the "askıda" food feature.

* Search and Filter:
Recipients could search for available food based on type, location, quantity, and dietary preferences.
Users shall filter food donations by type, location, quantity, or dietary preferences.

* Notifications:
Users shall receive notifications about new food donations, reservation confirmations, and reminders for pick-up.

* Rating and Feedback:
Users shall rate and provide feedback on food providers.

* Food Safety Information:
Food providers provide information on food safety guidelines and expiration dates to ensure safe consumption.

* Rewards System:
Implement a rewards system to incentivize consistent food donors or businesses.

* Volunteering Options:
Users could volunteer for food distribution or collection efforts.

* Admin Dashboard:
Admin could view reports, insights, and analytics on food donations and utilization.
Analytics include trends and patterns in food waste and donations.

* Multilingual Support:
The platform offers multiple language options.


## 3. 3. Non-Functional Requirements
* Performance:
The platform should handle a scalable number of users and transactions.

* Security:
Ensure the security of user data and transactions through encryption and secure authentication.

* Usability:
The interface should be intuitive, user-friendly, and accessible.

* Reliability:
The system should be reliable with minimal downtime for maintenance.

* Compatibility:
The platform should be compatible with popular web browsers and mobile devices.

* Scalability:
Design the system to handle potential growth in user numbers and geographical expansion.

* Maintainability:
The system should be easy to maintain and update. 

# 4. Analysis UML
## 4. 1. Use Cases
### 4.1.1 Register


<img width="468" height="200" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/62833425/aeccdcc5-6d2e-4394-8742-b28e0f62d072" />

Actor: User


Use Case Number: UC1

Overview: This use case is for the user's action to use the system features.

Related Use Cases: -

Typical Flow Description(Primary Scenario):

Precondition:
* The user opens the application.

Postcondition:
* The user has successfully registered in the system.

1. The user opens the application.
2. The user enters e-mail, name, surname, password, location, preferences, dietary restrictions, language, and user type to register in the system.
3. The system checks the entered information and approves it.
4. The user successfully registers in the system.

Alternative Flow Description(Secondary Scenario):

-Precondition:
* The user entered account details during registration.

-Postcondition:
* The system notifies the user of the invalid account details and guides them to correct the errors.

1. The user opens the application.
2. The user enters e-mail, name, surname, password, location,  preferences, dietary restrictions, language, and user type to register in the system.
3. The system checks the entered information and rejects it.
4. The system notifies the user of the invalid account details and guides them to correct the errors. If the data are valid, the account is created successfully. If not, the corrective loop continues until valid details are provided.


### 4.1.2. Login
<img width="468" height="288" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/62833425/e2a53160-c99d-45d7-a92a-e10059fb3556" />

Actor: User
Use Case Number: UC2

Overview:  It is the system that the user loads the information system to connect and use it.

Related Use Cases: UC1

Typical Flow Description(Primary Scenario):

-Precondition:
* The user must be enrolled in the system to log in.

-Postcondition:
* The user has successfully logged in and is ready to use the system.

1. The user first opens the application.
2. The user enters an e-mail and password to log in to the system.
3. The system checks the entered information and approves it.
4. The user logs into the system.


Alternative Flow Description(Secondary Scenario):

Precondition:
* The user entered account details during Sign-in.

Postcondition:
* The system notifies the user of the invalid account details and guides them to correct the errors.

1. The user opens the application.
2. The user enters an e-mail, and password to login into the system.
3. The system checks the entered information and rejects it.
4. The system notifies the user of the invalid account details and guides them to correct the errors. If the data are valid, the account is created successfully. If not, the corrective loop continues until valid details are provided.



### 4.1.3. Posting the Food
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/562c8fb8-6d36-430c-8046-ce5d41300461)

Actor: Food Provider (e.g., Farmer, Manufacturer, Retailer)
Use Case Number: UC3

Overview: Posting the food information use case enables Food Providers to share information about available food on the platform. This information includes details such as the type of food, quantity, geolocation, shelf life, expiration date, food safety guidelines, and handling instructions. Food Providers can choose to list the food for sale or make it available for donation through the "askıda" feature.

Related Use Cases: UC1, UC2

Typical Flow Description(Primary Scenario):

Precondition:
* The Food Provider is logged into the system (UC1).
* The Food Provider can access the “Posting the food information” feature.

Postcondition:
* The food information is visible on the platform for potential recipients.
* Users (Recipients) can search for and find this listing based on their preferences and needs (UC2).

1. The system displays the "Posting the food information" form.
2. Food Provider navigates to the "Posting the food information" section of the platform.
3. The system prompts the Food Provider to input details about the food information:
> * Type of food.
> * Quantity available.
> * Geolocation or location where the food is available.
> * Shelf life and expiration date.
> * Information on food safety guidelines and handling instructions.
> * Whether the food is on sale or available for donation through the "askıda" feature.
4. The Food Provider provides the necessary details.
5. The system validates the information entered by the Food Provider.
6. The food information is posted on the platform if the information is valid.

Alternative Flow Description(Secondary Scenario):

Precondition
* The Food Provider is logged into the system (UC1).
* The Food Provider can access the “Post a Listing” feature.
	
Postcondition:
1. The listing is published on the platform and becomes visible to potential buyers.
2. The system displays the "Posting the food information" form.
3. The Food Provider navigates to the "Posting the food information" section of the platform.
4. The system instructs the Food Provider to input details about the food listing:
> * Type of food.
> * Quantity available.
> * Geolocation or location where the food is available.
> * Shelf life and expiration date.
> * Information on food safety guidelines and handling instructions.
> * Whether the food is on sale or available for donation through the "askıda" feature.
5. The Food Provider provides the necessary details.
6. The system offers the Food Provider the option to specify discount details.
7. The Food Provider determines the discount details.
8. The system verifies the information entered by the Food Provider.
9. The Food information is published on the platform and becomes visible to potential buyers if the information is valid.

### 4.1.4. Update Post
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/305b0764-c88c-4deb-8347-e6d98c2b5e0a)

Actor: Food Provider (e.g., Farmer, Manufacturer, Retailer)

Use Case Number: UC4

Overview: The Update Post use case allows Food Providers to apply updates to food items listed during the posting process. This feature allows the Food Provider to attract potential buyers by offering up-to-date features.

Related Use Cases: UC2, UC3

Typical Flow Description(Primary Scenario):

Precondition
* The Food Provider is logged into the system (UC1).
* The Food Provider has accessed the "Update Post" feature during the food information posting process.

Postcondition:
* Updates are applied to the food product and the listing is successfully published on the platform.
	
1. The system prompts the Food Provider to supply update details during the food information posting process.
2. The Food Provider decides to apply updates to the listed food item.
3. The system guides the Food Provider to enter the update details.
4. The Food Provider provides the required update details.
5. The system validates the entered update information.
6. If the update details are valid, the system applies the update to the listed food item.
7. The Food Provider completes the remaining steps of the food information posting process as outlined in UC3 (Posting the food information).
8. The system verifies all entered information, including the updates, and if everything is valid, the listing is successfully posted on the platform.

Alternative Flow Description(Secondary Scenario):
Precondition
* The Food Provider has accessed the "Update Post" feature during the food information posting process.

Postcondition:
* The system notifies the Food Provider of the invalid update details and guides them to correct the errors.

1. If the entered update details are incomplete or invalid, the system provides an error message.
2. The Food Provider is directed to correct the errors in the update information.
3. The Food Provider revises the update details.
4. The system re-validates the corrected update information.
5. If the update details are now valid, the Food Provider proceeds with the posting food information process. If not, the corrective loop continues until valid update details are provided.

### 4.1.5. Post Rate or Comment
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/7789d1f4-ab48-41fa-b16f-bd50a262442c)

Overview: This use case enables users to provide feedback on food providers and recipients through a rating system and comments. This feature enhances the community engagement aspect of the platform, allowing users to share their experiences and contribute to the reputation of donors and recipients.

Related use cases: UC3

Typical Flow Description(Primary Scenario):

Precondition:
* User is logged into the system.
* User navigates to a food provider's or recipient's profile page.

Postcondition:
1. The system records the ratings and comments made by users.
2. Average rating for the food provider or recipient is updated.
3. The system records the ratings and comments made by users.
4 The average rating for the food provider or recipient is updated.
5. The user selects a food provider or recipient.
6. The user views the profile page of the selected entity.
7. The user finds and clicks on the "Rate and Comment" button.
8. The system presents a form for the user to input a rating (e.g., on a scale of 1 to 5) and provide comments.
9. The user can choose to input a rating, provide comments, or both.
10. The user submits the rating and/or comments.
11. The system updates the average rating for the food provider or recipient.

Alternative Flow Description(Secondary Scenario):

* 1st

Precondition
* User is on the rating and commenting form.

* Postcondition
1. User gets an error message.
2. The system shows the relevant prompts to the user to provide both a rating and comments.
3. The user can choose to fill out the rating, leave comments, or both.
4. The user attempts to submit the form.
5. The system validates the input and updates the average rating for the food provider or recipient accordingly.

* 2nd

Precondition
* The user has already left a rating and a comment.
	
Postcondition
1. User's edited rating and comment are recorded in the system.
2. Average rating for the food provider or recipient is updated.
3. The user returns to the profile page of the food provider or recipient.
4. The user clicks on the "Edit Rating and Comment" button.
5. The system displays the existing ratings and comments.
6. The user edits the rating and/or comments.
7. The user submits the edited rating and comments.
8. The system updates the average rating for the food provider or recipient.

### 4.1.6. Provide Volunteering Action
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/3ff39d91-cc5f-4860-91b1-30c67e217dc2)

Actor: Volunteer, Admin

Use Case Number: UC6

Overview: This use case allows users to participate in volunteer work by choosing an available volunteer posting. The use case allows users to participate in available volunteer work.

Related use cases: UC2

Typical Flow Description(Primary Scenario):

Precondition:
* User is logged into the system.
* There exists an available volunteer event recommended to users.

Postcondition:
1. Users get confirmation.
2. Users choose a volunteer work they want to participate in.
3. Users get confirmation.

### 4.1.7. Input Food Items
<img width="468" height="288" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/110233716/1bfe99a8-19d0-444e-a8fc-5823f069da8f" />

Use Case Number: UC7

Actor: Donor

Overview: Involves donors listing surplus food items on the platform for recipients to view and request.

Related Use Cases: UC2, UC8
 
Typical Flow Description:

Precondition:
* The donor is logged into the food-sharing platform.
* The donor has surplus food items to donate.
 
Postcondition:
* Food items are listed on the platform for recipients to view and request.
 
1. The donor accesses the platform's donation section to add new listings for surplus food items.
2. They input details such as food type, quantity, location, and expiration date for the listed items.
3. The system adds the food listings to the platform's available donations.
 
Alternative Flow Description:

Precondition:
* The donor is logged into the food-sharing platform.
* The donor has surplus food items to donate.
 
Postcondition:
* Food items are not successfully listed due to an error.
 
1. The donor attempts to add new listings for surplus food items.
2. If the system encounters an error (e.g., technical issue, incomplete information), it prompts the donor with an error message.
3. The donor reviews and rectifies the issue causing the error, then re-attempts to list the food items.




### 4.1.8. Select Food Items
<img width="468" height="288" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/110233716/a2030f4e-730e-47d1-9501-564384d82aaf" />

Use Case Number: UC8

Actor: Recipient and Donor

Overview: Involves recipients browsing and selecting available surplus food items listed by donors and sending a request to the donor for the selected items.

Related Use Cases:UC2, UC7
 
Typical Flow Description:

Precondition:
* The recipient is logged into the food-sharing platform.
* The recipient is in need of food items available for donation.
 
Postcondition:
* A request notification is sent to the donor for the selected food items.
 
1. The recipient browses available surplus food listings posted by donors on the platform.
2. They select specific food items they require and send a request to the donor for those items.
3. The system generates and sends a notification to the donor informing them of the recipient's request for the selected items.
 
Alternative Flow Description:

Precondition:
* The recipient is logged into the food-sharing platform.
* The recipient is in need of food items available for donation.
 
Postcondition:
* The recipient encounters an error while sending the request.
 
1. The recipient attempts to select and send a request for specific food items.

2. If the system encounters an issue (e.g., network problem, incomplete request), it prompts the recipient with an error message.

3. The recipient reviews and rectifies the issue causing the error, then re-attempts to send the request to the donor.

### 4.1.9. Purchase Food Item
<img width="468" height="288" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/110233716/975eb303-aca0-44fc-8676-b147375f7ef8"  />

Use Case Number: UC9

Actor: Buyer

Overview: The Making a Purchase use case allows buyers to select surplus food items listed by businesses, add them to a cart, confirm the purchase, and process the payment for the selected items. The use case involves browsing through available food listings, adding items to the cart, confirming the purchase, and initiating the payment process through the platform's payment gateway.

Related Use Cases:UC2

Typical Flow Description:

Precondition:
* User is logged into the food-sharing platform.
* User has selected surplus food items for purchase.

Postcondition:
* Purchased items are recorded in the user's purchase history.
* Payment is processed successfully.
* User receives a confirmation of the completed purchase.

1. System displays available food listings from businesses.
2. User adds selected items to the cart.
3. User proceeds to the checkout page.
4. User reviews and confirms the purchase.
5. System checks availability and stock of selected items.
6. Payment gateway initiates payment processing.
7. Payment is successfully processed and confirmed.
8. User receives a confirmation of the completed purchase.

Alternative Flow Description:

Precondition:
* User is logged into the food-sharing platform.
* User has selected surplus food items for purchase.

Postcondition:
* User receives an error message prompting them to review the selection.

1. System displays available food listings from businesses.
2. User adds selected items to the cart.
3. User proceeds to the checkout page.
4. User reviews and attempts to confirm the purchase.
5. System detects unavailability or stock depletion of selected items.
6. User receives an error message indicating unavailable items.
7. Users are prompted to review and remove unavailable items.

## 4. 2. DFD Diagrams
### 4.2.1. Level 0 DFD
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/134106153/0b22e1a7-1851-466c-bc94-5808c3c97c87)

### 4.2.2. Level 1 DFD
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/134106153/44db1174-3c57-4ccc-82e6-2858d1d65f10)
