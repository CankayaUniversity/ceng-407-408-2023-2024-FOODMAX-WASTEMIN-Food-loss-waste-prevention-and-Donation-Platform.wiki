# 1. Introduction

## 1. 1. Purpose
The purpose of this document is to provide a comprehensive overview of the requirements for the development of the FOODFULL-WASTELESS platform. This platform aims to address the global issue of food waste by connecting donors with those in need through a user-friendly and technologically advanced system.

## 1. 2. Scope of Project
The scope of the project includes the development of a web and mobile platform that facilitates the donation, matching, and distribution of surplus food. The platform will utilize machine learning algorithms, predictive analytics, and advanced technologies to create an efficient and personalized system.

## 1. 3. Glossary
UI: User Interface

# 2. Overall Description

## 2. 1. Product Perspective
### 2. 1. 1. Vision:
FOODMAX-WASTEMIN envisions a world where surplus food is efficiently channeled to those in need, fostering sustainability, fairness, and inclusivity in our global food ecosystem. Our platform is dedicated to reducing food waste, addressing hunger, and contributing to a better world for all.

### 2. 1. 2. Purpose:
FOODMAX-WASTEMIN serves as a dynamic and inclusive platform, acting as a central hub for donors and recipients. By leveraging cutting-edge mobile and web technologies, the platform empowers a diverse range of donors—farmers, manufacturers, food service companies, and retailers—to easily share information about surplus food. Simultaneously, it provides a user-friendly interface for recipients, facilitating seamless access to the food they require.

### 2. 1. 3. Features and Functionality:
* User Profiles://
Users can create profiles with preferences, dietary restrictions, and other relevant information.

* Donor Interface:
Donors (farmers, manufacturers, retailers) can post information about available food, including quantity, geolocation, shelf life, and expiration date.

* //Recipient Interface:
Recipients can search for available food, make reservations, and receive personalized recommendations.

* Volunteer Opportunities:
Users can volunteer for food distribution or collection efforts.
Language and Filter Options:
The platform will support multiple languages and provide filters for users to refine food donation searches.

* Machine Learning Matching:
Advanced algorithms will match food donations with recipient preferences.

* Notifications and Reminders:
Users will receive notifications about new donations, reservation confirmations, and pick-up reminders.

* Rating and Feedback System:
Users can rate and provide feedback on donors and recipients.

* Rewarding System:
Users will earn badges based on meaningful contributions, moving beyond purchase count to recognize positive actions. Achievements may include titles like "Sustainable Shopper," "Community Champion," or "Zero-Waste Warrior." Users receive personalized notifications when they achieve a new badge, adding a sense of accomplishment and recognition to their efforts. This notification highlights their positive impact on the FOODMAX-WASTEMIN community.

* Admin Dashboard:
Administrators can view reports, insights, and analytics on food donations and utilization.

* Security and Privacy:
Implement secure authentication and data protection measures.

### 2. 1. 4. Commitment to Impact:
FOODMAX-WASTEMIN is committed to reducing food waste, enhancing food security, and improving nutrition for those with limited income. Through technological innovation and data-driven solutions, we aim to combat malnutrition, hunger, and food insecurity, fostering a sustainable and fair food ecosystem for a better world.

With FOODMAX-WASTEMIN, we aspire to create a future where surplus food becomes a lifeline for those in need, making positive contributions to social, economic, and environmental well-being.

## 2. 2. User Characteristic
* Administrators: Platform administrators overseeing the system.
* User: Contributing to the system by buying on-sale items and getting donations.
* Food Provider: Farmers, manufacturers, food service companies, retailers, and donors, submit listings.
* Volunteers: Users willing to participate in food distribution or collection efforts.

# 3. Requirements Specification

## 3. 1. User Interface Requirements

### 3. 1. 1. User Interfaces
A clear dashboard outlining the food contributions and alerts that are accessible is displayed when the user interface opens. Users create custom profiles by entering their nutritional needs, volunteer interests, and preferences. Filtering by kind, amount, location, and expiration date, they browse food offerings.

Users tap or click to request food, and donors receive alerts for confirmation. Expiration dates, handling directions, and storage information are all included in the safety precautions for each listing. Users receive notifications about new donations, confirmations, and collection times along with helpful reminders to help them remember not to miss any pickups.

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

* Payment Processing Devices:///
Indicate if a feature that allows for donations or financial transactions is compatible with online payment gateways or card readers.

### 3. 1. 3. Software Interfaces
Our food-sharing platform's software interface provides a convenient online and mobile application experience. Users may design unique profiles that include information about their dietary requirements, interests in volunteering, and preferences. Food donations are listed by donors with information on the amount, location, shelf life, and expiration dates. Based on their requirements, recipients may quickly browse and sort among the food offerings that are accessible.

The platform makes sure that every listing is safe by clearly showing handling instructions, expiration dates, and food safety rules. Food may be requested by recipients and donors alike, allowing for safe and effective distribution. Donors are notified when requests are made.

Notifications on new donations, confirmations of reservations, and pickup times are sent to users. Reminders for scheduled pickups keep the redistribution process running smoothly. Additionally, the website provides volunteer opportunities to promote community participation in food distribution initiatives.
The platform offers a variety of language options to serve a wide range of users. By allowing users to review and comment on contributors and recipients, the community is encouraged to participate responsibly and confidence is fostered.
To combat food waste and vulnerability, this interface seeks to establish a feeling of community responsibility by providing a safe, effective, and engaging platform that links donors and beneficiaries.

## 3. 2. Functional Requirements
* User Authentication and Creating Profiles:
Users can create accounts with personal information.
Donors (farmers, manufacturers, food service companies, retailers)// and recipients can have separate profiles.
Users can set preferences and dietary restrictions in their profiles.

* Food Posting:
Food providers can post information on available food, including quantity, geolocation, distance, shelf life, and expiration date.
Donors can specify if the food is available for donation at a supermarket through the "askıda" food feature.

* Search and Filter:
Recipients can search for available food based on type, location, quantity, and dietary preferences.
Users can filter food donations by type, location, quantity, or dietary preferences.

* Notifications:
Users receive notifications about new food donations, reservation confirmations, and reminders for pick-up.

* Rating and Feedback:
Users can//shall rate and provide feedback on food providers.

* Food Safety Information:
Food providers provide information on food safety guidelines and expiration dates to ensure safe consumption.

* Rewards System:
Implement a rewards system to incentivize consistent food donors or businesses.

* Volunteering Options:
Users can volunteer for food distribution or collection efforts.

* Admin Dashboard:
Admin can view reports, insights, and analytics on food donations and utilization.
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
