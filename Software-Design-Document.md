# Introduction
## Scope  
The Food-Sharing Platform seeks to establish a digital ecosystem that is inclusive and links surplus food givers with disadvantaged beneficiaries. The platform uses technology to assure effective distribution, reduce food waste, and make food contributions easier while encouraging a community-driven strategy to fight poverty and advance sustainability.
## Glossary  
## Motivation  
Our platform aims to close the gap between surplus food and hunger. This gap is what motivates us. Through the use of technology and community involvement, we want to turn extra food into a source of nutrition for people who are less fortunate. Our mission is driven by the desire to reduce food waste and give sustenance in order to promote a more just and sustainable future.
# System Design
## Class Diagram   
![UML class (2)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/108717513/07638b55-f900-4804-8e03-08e005c3f8ac)

# Architecture Design of Simulation 
### 1. Register 
Summary: This system delineates the process by which a user registration to the platform for using the system features.

Actor: User

Precondition: The user must run the program.

Basic Sequence:

Prompt to Register: To register in the system, the user must create an account and provide e-mail, name, surname, password, location, preferences, dietary restrictions, language, and user type information.

Validate Information: The system verifies the entered information and confirms if the match is valid. Thus, the user is logged in to the system.

Proceed or Continue Correction Loop: The user can enter the system if the account details are now valid. If not, the corrective loop continues until valid information is provided

Exception:
	Validation Error:
Errors may occur in the login process if the information entered during the login process consists of invalid characters or if it attempts to register an already existing account. Due to these errors, the user cannot log in to the system.

Post Conditions: The user has successfully registered in the system.

Priority: High

### 2. Login
Summary: This system delineates how a user login to the information system to connect and use the system features.

Actor: User

Precondition: The user must be enrolled in the system to log in.


Basic Sequence:

Prompt Information: To log into the system, the user enters an e-mail and password.
	
Validate Information: The system verifies the entered information and confirms whether the match is valid. The information provided must already be registered in the system for this to occur.

Proceed or Continue Correction Loop: The user can enter the system if the account details are now valid. If not, the corrective loop continues until valid information is provided.

Exception:
	
Validation Error:If the information entered during the login process does not match an account registered in the system, an error is observed in verifying the information. Due to these errors, the user cannot log in to the system.


Post Conditions: The user has successfully logged in to the system.

Priority: High

### 3. Posting the Food
Summary:
This system delineates the step-by-step process by which a Food Provider posts information about available food on the platform.

Actor:
Food Provider 

Precondition:
The Food Provider is logged into the system (UC1) and has access to the "Posting the food information" feature.

Basic Sequence:

Start Posting Process:
Initiates the process of posting food information.

Display Posting Form:
The system displays the form for posting food information.

Navigate to Posting Section:
Food Provider navigates to the dedicated "Posting the food information" section.

Input Food Information:
Food Provider inputs essential details about the available food:
Type of food.
Quantity available.
Geolocation or location.
Shelf life and expiration date.
Food safety guidelines and handling instructions.
Sale or "askıda" donation availability.

Provide Details:
Additional details may be provided, such as discount information (if applicable).

Validate Information:
The system validates the entered information.
If information is valid, proceed to 7.
If there is an error, go to [Error Handling].

Post Food Information:
The validated food information is posted on the platform.

End Process:
The posting process concludes.

Alternative Sequence (Error Handling):

Validate Information:
The system validates the entered information.
If information is valid, proceed to 7.
If there is an error, go to [Error Handling].

Handle Error:
The system manages the error, e.g., displaying an error message.

Return to Input:
Food Provider returns to step 4 (Input Food Information) to correct errors.
Exception:

System Error:
System errors may occur, such as unavailability of selected items or processing failures.
These errors could prevent successful completion of the posting process.

Post Conditions:
The posted food information is visible on the platform for potential recipients.
Users (Recipients) can search for and find this listing based on their preferences and needs.

Priority:
Moderate
### 4. Update Post
Summary:
This system illustrates the process of Food Providers applying updates to food items listed during the posting process, allowing them to attract potential buyers with up-to-date features.

Actor:
Food Provider 

Precondition:
The Food Provider is logged into the system and has accessed the "Update Post" feature during the food information posting process.


Basic Sequence:

Prompt to Supply Update Details:
The system prompts the Food Provider to supply update details during the food information posting process.

Decision to Apply Updates:
The Food Provider decides to apply updates to the listed food item.

Guide to Enter Update Details:
The system guides the Food Provider to enter the update details.

Provide Update Details:
The Food Provider provides the required update details.

Validate Update Information:
The system validates the entered update information.

Apply Update (If Valid):
If the update details are valid, the system applies the update to the listed food item.

Complete Remaining Steps:
The Food Provider completes the remaining steps of the food information posting process as outlined in UC3 (Posting the food information).

Verify Information and Post:
The system verifies all entered information, including the updates, and if everything is valid, the listing is successfully posted on the platform.

Alternative Flow Description (Secondary Scenario):

Invalid Update Details:
If the entered update details are incomplete or invalid, the system provides an error message.

Correct Errors in Update Information:
The Food Provider is directed to correct the errors in the update information.


Revise Update Details:The Food Provider revises the update details.

Re-validate Update Information:
The system re-validates the corrected update information.


Proceed or Continue Correction Loop:
If the update details are now valid, the Food Provider proceeds with the posting food information process.
If not, the corrective loop continues until valid update details are provided.

Exception:

System Error:
System errors may occur, such as unavailability of selected items or processing failures during the update process.
These errors could impede the successful completion of the update post process.



Post Conditions:
Updates are applied to the food product, and the listing is successfully published on the platform.

Priority:
Moderate
### 5. Post Rate or Comment
Summary: This system is used by user, users can comment and rate food listings and food providers. In addition to this we can edit or delete comments.
Actor: User
Precondition: User must run the program, be logged in to the system.   
  
Basic Sequence:  
Users must be logged in to the system.  
Users shall choose the food listing or food provider.  
Users can rate the food listing or food provider by inputting a value.  
Users can comment on the food listing or food provider by inputting a value.
Users can edit the comment.
  
Exception: Database connection can be failed. 
 Post Conditions: None   
Priority: Low 
### 6. Provide Volunteering Action
Summary: This system is used by users to make volunteering posts available for users.
Actor: User
Precondition: User must run the program, be logged in to the system, there should be available volunteering events.
  
Basic Sequence:  
Users must be logged in to the system.  
Users see a list of available volunteer events.  
Users choose the event they want to provide volunteering to.
Users apply to the volunteering event.
  
Exception: Database connection can be failed. The volunteering event may have got unavailable.
 Post Conditions: None   
Priority: Low 
### 7. Input Food Items
Summary: This system enables donors and administrators to manage surplus food listings. Donors can add new surplus food items for donation, while administrators oversee and maintain the listings.

Actor: Donor, Administrator

Precondition: The user must be logged into the food-sharing platform.

Basic Sequence:  
1. Donor Actions:
   - Donors access the platform's donation section to add new surplus food listings.
   - Details such as food type, quantity, location, and expiration date are entered for the items.
   - The system adds the new food listings to the platform's available donations.

2. Alternative Sequence (Error Handling):
   - If an error occurs during the listing process (e.g., technical issue, incomplete information), the system prompts the donor with an error message.
   - The donor reviews and rectifies the issue causing the error, reattempting to list the food items.

3. Administrator Actions:
   - Administrators oversee the listing process, ensuring the accuracy and integrity of the listings.

Exception:
- Database connectivity issues may occur, leading to a failure in listing or updating food items.

Post Conditions:
- Successful addition of surplus food items to the platform's available donations or resolution of errors during the listing process.

Priority: Moderate
### 8. Select Food Items
Summary: This functionality allows recipients and donors to interact in the process of selecting and requesting surplus food items available for donation.

Actor: Recipient, Donor

Precondition: The recipient must be logged into the food-sharing platform and actively seeking available food items for donation.

Basic Sequence:  
1. Recipient Actions:
   - The recipient explores available surplus food listings posted by donors on the platform.
   - Specific food items meeting their requirements are selected.
   - A request is sent by the recipient to the donor for the selected items.

2. System Notification:
   - The system generates and dispatches a notification to the respective donor, informing them of the recipient's request for specific surplus food items.

Alternative Sequence (Error Handling):
1. Recipient Actions (Error Handling):
   - In case of an encountered error while sending the request (e.g., network issue, incomplete request), the system notifies the recipient with an error message.
   - The recipient reviews and rectifies any issues causing the error, then re-attempts to send the request to the donor.

Exception:
- System errors may occur, such as network issues or incomplete requests, leading to a failure in sending the recipient's request to the donor.

Post Conditions:
- Successful submission of the recipient's request to the donor for specific surplus food items.
- Resolution of any encountered errors during the request submission process.

Priority: Moderate
### 9. Purchase Food Items
Summary: The Making a Purchase use case facilitates the process for buyers to browse, select, confirm, and purchase surplus food items listed by businesses via the food-sharing platform.

Actor: Buyer

Precondition: The buyer must be logged into the food-sharing platform and have selected surplus food items for purchase.

Basic Sequence:  
1. User Actions:
   - The system displays available surplus food listings from businesses to the buyer.
   - The buyer selects specific surplus food items and adds them to their cart for purchase.
   - Proceeding to the checkout page, the buyer reviews and confirms the purchase.

2. System Processes:
   - Availability and stock of selected items are verified by the system.
   - The platform's payment gateway initiates payment processing for the selected items.
   - Upon successful payment confirmation, the purchased items are recorded in the buyer's purchase history.
   - A confirmation of the completed purchase is sent to the buyer.

Alternative Sequence (Error Handling):
1. User Actions (Error Handling):
   - If an error occurs, such as unavailability or stock depletion of selected items, the system notifies the buyer with an error message.
   - Buyers are prompted to review and remove the unavailable items from their cart.

Exception:
- System errors may occur, such as unavailability of selected items or payment processing failures, leading to errors in completing the purchase.

Post Conditions:
- Successful processing and confirmation of the purchased items, recorded in the buyer's purchase history.
- Resolution of any encountered errors during the purchase process.

Priority: Moderate
## Activity Diagram
### 1. Register
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/62833425/6b06a08a-8ef3-4e1f-b56c-1140c288d060)
### 2. Login
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/62833425/9666f052-47fc-4313-8dbf-af2563787b89)
### 3. Posting the Food 
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/134106153/b86fe2ce-6e64-4e8a-ac8e-74f6bd6fd21a)
### 4. Update Post
![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/134106153/0fbb1f74-399a-46d9-9001-fa54ea819d4f)
### 5. Post Rate or Comment
![Activity diagram (2)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/108717513/7e190ab5-b95b-4c0a-9124-49947c2e9b36)
### 6. Provide Volunteering
![Activity diagram (3)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/108717513/4a5aa9c6-9f5e-4a5c-ae7d-69a302457b62)
### 7. Input Food Items
![InputFood](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/110233716/3961dc45-4ef8-48cc-b1c9-25cd8dc4c56c)
### 8. Select Food Items
![SelectFood](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/110233716/a09ff2fc-e1ef-4d21-8c83-a26a34d3a6da)
### 9. Purchase Food Items
![purchaseFoodItem](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/110233716/c4becf91-2617-4d6f-a986-96d104608bca)
## System Interface
### Start Page
![Home Page - 1'](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/c845016d-8fcc-4024-a962-fef28f94b1fa)
![Home Page - 2'](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/7d7603b0-fac9-4c41-8565-726684c0fb48)
![Home Page - 3'](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/d1671640-c7e3-4357-92df-96c2ca652655)
### Register
![Register](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/1d44135b-5527-402e-917c-5f590a6f6656)
### Login
![Login](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/d3999ecc-36fd-4fbc-b951-3bee94c4ae0d)
### Home Page
![Main](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/c00b2f78-afac-46bd-b599-019d07805c5c)
### Donation Feed
![Donation](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/94cf2452-9b00-4fcf-a752-4a99264a0c6c)
![Donations to pick up - Reserve](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/96614a6e-11d2-4d50-81c2-a2bc3e926037)
### Reservation Confirm Page
![Reservation confirmed](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/b012d92a-f753-4bb2-b31e-3251b92e5941)
### Creating a Donation Post Page
![Donation post](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/ed80d358-d288-4a13-b2bc-fc901d51c7b3)
### Location of Food Providers Page
![Select location](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/assets/95955738/9c9c6630-3449-4479-98da-58e3a7648881)
