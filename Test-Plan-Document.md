# Table of Contents

1. **INTRODUCTION**
    1.1. [Version Control](#version-control)  
    1.2. [Overview](#overview)  
    1.3. [Scope](#scope)  
    1.4. [Terminology](#terminology)  
2. **FEATURES TO BE TESTED**
    2.1. [User Registration (UR)](#user-registration-ur)  
    2.2. [User Login (UL)](#user-login-ul)  
    2.3. [Food Posting (FP)](#food-posting-fp)  
    2.4. [Update Food Post (UF)](#update-food-post-uf)  
    2.5. [Rating and Feedback (RF)](#rating-and-feedback-rf)  
    2.6. [Food Item Selection (FS)](#food-item-selection-fs)  
    2.7. [Purchase Food Item (PF)](#purchase-food-item-pf)  
    2.8. [Recommendation System (RC)](#recommendation-system-rc)  
3. **FEATURES NOT TO BE TESTED**
    3.1. [Payment Processing](#payment-processing)  
    3.2. [Hardware Compatibility](#hardware-compatibility)  
    3.3. [Data Backup and Recovery](#data-backup-and-recovery)  
    3.4. [Network Security](#network-security)  
    3.5. [Performance under Extreme Load](#performance-under-extreme-load)  
    3.6. [Cross-Browser Compatibility](#cross-browser-compatibility)  
4. **ITEM PASS/FAIL CRITERIA**
    4.1. [Exit Criteria](#exit-criteria)  
5. **REFERENCES**
6. **TEST DESIGN SPECIFICATIONS**
    6.1. [User Registration (UR)](#user-registration-ur)  
        6.1.1. [Subfeatures to be tested](#subfeatures-to-be-tested)  
        6.1.2. [Test Cases](#test-cases)  
    6.2. [User Login (UL)](#user-login-ul)  
        6.2.1. [Subfeatures to be tested](#subfeatures-to-be-tested-1)  
        6.2.2. [Test Cases](#test-cases-1)  
    6.3. [Food Posting (FP)](#food-posting-fp)  
        6.3.1. [Subfeatures to be tested](#subfeatures-to-be-tested-2)  
        6.3.2. [Test Cases](#test-cases-2)  
    6.4. [Update Food Post (UF)](#update-food-post-uf)  
        6.4.1. [Subfeatures to be tested](#subfeatures-to-be-tested-3)  
        6.4.2. [Test Cases](#test-cases-3)  
    6.5. [Rating and Feedback (RF)](#rating-and-feedback-rf)  
        6.5.1. [Subfeatures to be tested](#subfeatures-to-be-tested-4)  
        6.5.2. [Test Cases](#test-cases-4)  
    6.6. [Food Item Selection (FS)](#food-item-selection-fs)  
        6.6.1. [Subfeatures to be tested](#subfeatures-to-be-tested-5)  
        6.6.2. [Test Cases](#test-cases-5)  
    6.7. [Purchase Food Item (PF)](#purchase-food-item-pf)  
        6.7.1. [Subfeatures to be tested](#subfeatures-to-be-tested-6)  
        6.7.2. [Test Cases](#test-cases-6)  
    6.8. [Recommendation System (RC)](#recommendation-system-rc)  
        6.8.1. [Subfeatures to be tested](#subfeatures-to-be-tested-7)  
        6.8.2. [Test Cases](#test-cases-7)  
7. **Detailed Test Cases**


# Introduction

## 1.1. Version Control

| Version No | Description of Changes | Date       |
|------------|------------------------|------------|
| 2.0        | Second Version         | June 6, 2024 |


<!--EndFragment-->

## 1.2. Overview

Testing will confirm the usability, security, performance, and functioning of the Food Sharing Platform. In evaluating hardware and software interfaces, non-functional elements (such system
performance under load, data security, and user interface intuitiveness), and functional features (like user authentication and food posting) are all included. The objective is to guarantee that the platform satisfies specifications and offers stakeholders a dependable, safe, and easy-to-use experience.

## 1.3. Scope
This document's scope includes describing the Food Sharing Platform's testing protocols. It will address the goals, processes, and anticipated results of interface, functional, and non-functional testing test methods. It will also include information about the deliverables, test environment, and related dates and versions. The goal is to guarantee extensive testing to confirm that the platform performs, functions, is secure, and is user-friendly in accordance with specifications.

## 1.4. Terminology

# Acronyms and Definitions

| Acronym | Definition                    |
|---------|-------------------------------|
| UR      | User Registration             |
| UL      | User Login                    |
| FP      | Food Posting                  |
| UF      | Update Food Post              |
| RF      | Rating and Feedback           |
| FS      | Food Item Selection           |
| PF      | Purchase Food Item            |
| US      | User                          |
| FV      | Form Validation               |
| EAV     | Email Address Validation      |
| UV      | Username Validation           |
| PV      | Password Validation           |
| LA      | Login Authentication          |
| EH      | Error Handling                |
| IV      | Input Validation              |
| GI      | Geolocation Integration       |
| EDH     | Expiration Date Handling      |
| IU      | Image Upload                  |
| FVA     | Field Validation              |
| QU      | Quantity Update               |
| EDU     | Expiration Date Update        |
| RS      | Rating Systems                |
| CS      | Comment Submission            |
| RD      | Rating Display                |
| EB      | Event Browsing                |
| EDV     | Event Details Viewing         |
| BAF     | Browsing Available Food Items |
| FSO     | Filtering and Sorting Options |
| VFD     | Viewing Food Items Details    |
| REC     | Recommend Food Items          |
| BAFI    | Browsing Available Food Items |
| AIC     | Adding Items to Cart          |
| VCE     | Viewing Cart and Editing Items|
| CHP     | Checkout Process              |
| OC      | Order Confirmation            |
| OHT     | Order History and Tracking    |
| RC      | Recommendation System         |

## 2. FEATURES TO BE TESTED

This section lists and gives a brief description of all the major features to be tested. For each major feature, there will be a Test Design Specification added at the end of this document.

### 2.1. User Registration (UR)

Check that the user registration procedure is operating properly and that users are able to successfully create accounts.

### 2.2. User Login (UL)

Verify that users can access the system with their registered credentials by validating the login process.

### 2.3. Food Posting (FP)

Examine the features that enable users to submit details on the kinds, amounts, locations, and expiration dates of food donations that are available.

### 2.4. Update Food Post (UF)

Check that the procedure of updating the current food listings is accurate and up to date.

### 2.5. Rating and Feedback (RF)

Verify the function that allows users to rank and comment on other users (food suppliers or recipients), building trust and community.

### 2.6. Food Item Selection (FS)

Check how users browse, choose from surplus food products that donors have listed, and submit requests for the goods they want.

### 2.7. Purchase Food Item (PF)

Verify the steps involved in customers buying excess food items that companies mention, such as adding products to their carts, processing payments, and receiving purchase confirmations.

### 2.8. Recommendation System (RC)

Verify that the recommendation system captures user inputs, interacts with the Flask-server to retrieve and display recommendations, and supports navigation to the purchase screen with accurate parameters.

## 3. FEATURES NOT TO BE TESTED

### 3.1. Payment Processing

Payment processing calls for integration with external payment gateways and financial transactions, which are outside the purview of this document and necessitate specific testing protocols and compliance audits.

### 3.2. Hardware Compatibility

Since testing hardware compatibility necessitates access to numerous devices and configurations—which are normally examined individually and might not be possible within the parameters of this document—it is not included.

### 3.3. Data Backup and Recovery

System administrators and IT staff often manage sophisticated data storage methods and infrastructure independently, therefore testing data backup and recovery mechanisms is not included.

### 3.4. Network Security

It is outside the purview of this article to test network security mechanisms like firewall setups and intrusion detection systems.

### 3.5. Performance under Extreme Load

Since simulating large-scale user traffic necessitates specific techniques and resources, testing for performance under extreme load situations is not expressly covered. Performance testing teams usually handle this separately.

### 3.6. Cross-Browser Compatibility

Cross-browser compatibility testing is not included since it is outside the purview of this guide and necessitates access to several browsers and versions, which are usually evaluated independently.

## 4. ITEM PASS/FAIL CRITERIA

Comparing the actual test result with the expected result specified in the test case is the standard procedure for determining if a test case succeeds or fails.

### 4.1. Exit Criteria

The requirements that must be fulfilled for testing to be deemed successful and for the product to be prepared for release are outlined in exit criteria.

- 100% of the test cases are executed
- 95% of the test cases passed
- All High and Medium Priority test cases passed

## 5. REFERENCES

[1] [github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/wiki/Project-Report](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-FOODMAX-WASTEMIN-Food-loss-waste-prevention-and-Donation-Platform/wiki/Project-Report), June 6, 2024

## 6. TEST DESIGN SPECIFICATIONS

### 6.1. User Registration (UR)

#### 6.1.1. Subfeatures to be tested

#### 6.1.1.1. User Registration Form Validation (UR.FV)
Make sure that the user registration form's mandatory fields are correctly validated to avoid receiving incomplete or inaccurate data.

#### 6.1.1.2. Email Address Validation (UR.EAV)
To avoid duplication, confirm that the user's email address is typed correctly and does not already exist in the system.

### 6.1.2. Test Cases
Here list all the related test cases for this feature

#### Form Validation (UR.FV)
| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UR.FV.01 | 3.1.1        | H        | Attempt to submit the registration form without filling in any mandatory fields.     |
| UR.FV.02 | 3.1.1        | H        | Enter an invalid email address format (e.g., missing '@' symbol or domain name) in the email field. |
| UR.FV.03 | 3.1.1        | H        | Attempt to register with an email address that already exists in the system.         |
| UR.FV.04 | 3.1.1        | H        | Enter a weak password that does not meet the specified criteria (e.g., too short or lacks special characters) in the password field. |
| UR.FV.05 | 3.1.1        | H        | Enter a password in the password field and a different value in the confirm password field. |
| UR.FV.06 | 3.1.1        | M        | Attempt to submit the registration form without accepting the terms and conditions.  |
| UR.FV.07 | 3.1.1        | L        | Enter special characters (e.g., !@#$%) in the name and other fields.                 |


#### Email Address Validation (UR.EAV)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UR.EAV.01| 3.1.2        | H        | Enter an email address without the '@' symbol in the email field.                    |
| UR.EAV.02| 3.1.2        | H        | Enter an email address without the domain name (e.g., '.com', '.org') in the email field. |
| UR.EAV.03| 3.1.2        | H        | Enter an email address with invalid characters (e.g., spaces) in the email field.    |
| UR.EAV.04| 3.1.2        | H        | Attempt to register with an email address that already exists in the system.         |

### 6.2. User Login (UL)

#### 6.2.1. Subfeatures to be tested

#### 6.2.1.1. Username Validation (UL.UV)
Ensure that the entered username follows the specified format and validation rules.

#### 6.2.1.2. Password Validation (UL.PV)
Verify that the entered password meets the required criteria for strength and security.

#### 6.2.1.3. Login Authentication (UL.LA)
Confirm that the system authenticates the user's credentials correctly for successful login.

#### 6.2.1.4. Error Handling (UL.EH)
Test how the system handles various error scenarios during login attempts, such as incorrect credentials or account lockout.

### 6.2.2. Test Cases
Here list all the related test cases for this feature

#### Username Validation (UL.UV)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UL.UV.01 | 3.2.1        | H        | Enter a valid username containing alphanumeric characters only.                      |
| UL.UV.02 | 3.2.1        | H        | Attempt to enter a username containing special characters (e.g., !@#$%).             |
| UL.UV.03 | 3.2.1        | M        | Attempt to enter a username with leading or trailing spaces                          |

### Password Validation (UL.PV)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UL.PV.01 | 3.2.2        | H        | Enter a strong password containing a mix of uppercase letters, lowercase letters, numbers, and special characters. |
| UL.PV.02 | 3.2.2        | H        | Enter a weak password with fewer than 8 characters.                                 |
| UL.PV.03 | 3.2.2        | H        | Attempt to enter a password containing only letters (no numbers or special characters). |

### Login Authentication (UL.LA)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UL.LA.01 | 3.2.3        | H        | Attempt to log in with valid username and password credentials.                      |
| UL.LA.02 | 3.2.3        | H        | Try to log in with an invalid username and valid password.                           |
| UL.LA.03 | 3.2.3        | H        | Log in with a valid username and an incorrect password.                              |

### Error Handling (UL.EH)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UL.EH.01 | 3.2.4        | H        | Attempt to log in with no username provided.                                         |
| UL.EH.02 | 3.2.4        | H        | Try to log in with no password provided.                                             |
| UL.EH.03 | 3.2.4        | H        | Attempt to log in with incorrect username and password combinations.                 |

### 6.3. Food Posting (FP)

#### 6.3.1. Subfeatures to be tested

#### 6.3.1.1. Input Validation (FP.IV)
Ensure that all input fields for posting food are validated to prevent incorrect or malicious data entry.

#### 6.3.1.2. Geolocation Integration (FP.GI)
Verify that the geolocation functionality accurately captures and displays the location where the food is available.

#### 6.3.1.3. Expiration Date Handling (FP.EDH)
Test how the system handles expiration dates, ensuring that expired food items cannot be posted and that users are reminded to update listings with approaching expiration dates.

#### 6.3.1.4. Image Upload (FP.IU)
Ensure that users can upload images of the food items they are posting, and validate that the images are displayed correctly on the platform.

### 6.3.2. Test Cases
Here list all the related test cases for this feature

#### Input Validation (FP.IV)
| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| FP.IV.01 | 3.3.1        | H        | Attempt to submit a food posting with blank required fields.                         |
| FP.IV.02 | 3.3.1        | H        | Enter invalid characters (e.g., symbols) in the quantity field and verify if the system rejects the input. |
| FP.IV.03 | 3.3.1        | M        | Try to input a past date as the expiration date and ensure the system prevents posting expired food. |

### Geolocation Integration (FP.GI)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| FP.GI.01 | 3.3.2        | H        | Provide valid geolocation coordinates and verify if the system accurately displays the location on the map. |
| FP.GI.02 | 3.3.2        | H        | Enter invalid geolocation coordinates and ensure the system handles the error gracefully, providing appropriate feedback to the user. |

### Expiration Date Handling (FP.EDH)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| FP.EDH.01| 3.3.3        | H        | Post food with a future expiration date and verify that the listing is accepted.     |
| FP.EDH.02| 3.3.3        | H        | Attempt to post food with an expired expiration date and ensure the system rejects the posting. |

### Image Upload (FP.IU)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| FP.IU.01 | 3.3.4        | H        | Upload an image of the food item and verify that it is displayed correctly in the listing. |
| FP.IU.02 | 3.3.4        | M        | Test uploading images of various file formats (e.g., JPEG, PNG) and sizes to ensure compatibility. |

### 6.4. Update Food Post (UF)

#### 6.4.1. Subfeatures to be tested

#### 6.4.1.1. Field Validation (UF.FVA)
Ensure that all fields for updating a food post are validated to prevent incorrect or malicious data entry.

#### 6.4.1.2. Quantity Update (UF.QU)
Verify that users can update the quantity of food available for donation or sale in a posted listing.

#### 6.4.1.3. Expiration Date Update (UF.EDU)
Test the functionality to update the expiration date of a food item in a posted listing.

### 6.4.2. Test Cases
Here list all the related test cases for this feature

### Field Validation (UF.FVA)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UF.FVA.01| 3.4.1        | H        | Attempt to update a food post with blank required fields and verify if the system rejects the submission. |
| UF.FVA.02| 3.4.1        | H        | Enter invalid characters (e.g., symbols) in the quantity field during update and ensure the system prevents incorrect data entry. |
| UF.FVA.03| 3.4.1        | M        | Try to update a food post with a past expiration date and verify that the system rejects the update. |

### Quantity Update (UF.QU)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UF.QU.01 | 3.4.2        | H        | Update the quantity of a food item in a posted listing and verify that the changes are reflected accurately. |

### Expiration Date Update (UF.EDU)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| UF.EDU.01| 3.4.3        | H        | Modify the expiration date of a food item in a posted listing and ensure that the updated date is saved correctly. |

### 6.5. Rating and Feedback (RF)

#### 6.5.1. Subfeatures to be tested

#### 6.5.1.1. Rating System (RF.RS)
Ensure that users can rate other users (food providers or recipients) based on their experiences accurately.

#### 6.5.1.2. Comment Submission (RF.CS)
Test the functionality that allows users to submit feedback or comments along with their ratings.


### 6.5.2. Test Cases
Here list all the related test cases for this feature

### Rating Display (RF.RS)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| RF.RS.01 | 3.5.1        | H        | User A rates User B with a valid rating (e.g., 4 out of 5 stars) and ensure that the rating is successfully recorded. |
| RF.RS.02 | 3.5.1        | H        | Verify that users cannot submit ratings outside the allowed range (e.g., more than 5 stars) to ensure data integrity. |

### Comment Submission (RF.CS)

| TC ID    | Requirements | Priority | Scenario Description                                                                 |
|----------|--------------|----------|--------------------------------------------------------------------------------------|
| RF.CS.01 | 3.5.2        | H        | User A submits a comment along with a rating for User B's profile, ensuring that the comment is displayed accurately. |

### 6.6. Food Item Selection (FS)

#### 6.6.1. Subfeatures to be tested

#### 6.6.1.1. Browsing Available Food Items (FS.BAF)
Ensure users can browse through the list of available food items on the platform.

#### 6.6.1.2. Filtering and Sorting Options (FS.FSO)
Test the functionality that allows users to filter and sort food items based on criteria such as type, quantity, location, and dietary preferences.

#### 6.6.1.3. Viewing Food Item Details (FS.VFD)
Verify that users can view detailed information about individual food items, including description, quantity, expiration date, and donor information.

### 6.6.2. Test Cases
Here list all the related test cases for this feature

### Browsing Available Food Items (FS.BAF)

| TC ID     | Requirements | Priority | Scenario Description                                                                 |
|-----------|--------------|----------|--------------------------------------------------------------------------------------|
| FS.BAF.01 | 3.6.1        | H        | Navigate to the food items section and verify that all available food items are listed with relevant details. |

### Filtering and Sorting Options (FS.FSO)

| TC ID     | Requirements | Priority | Scenario Description                                                                 |
|-----------|--------------|----------|--------------------------------------------------------------------------------------|
| FS.FSO.01 | 3.6.2        | H        | Apply filters based on food type, quantity, location, and dietary preferences and verify that the displayed food items match the selected criteria. |
| FS.FSO.02 | 3.6.2        | M        | Test sorting options such as quantity, and expiration date, and ensure that the food items are sorted correctly. |

### Viewing Food Item Details (FS.VFD)

| TC ID     | Requirements | Priority | Scenario Description                                                                 |
|-----------|--------------|----------|--------------------------------------------------------------------------------------|
| FS.VFD.01 | 3.6.3        | H        | Click on a food item to view its details and verify that all relevant information, including description, quantity, expiration date, and donor information, is displayed accurately. |
| FS.VFD.02 | 3.6.3        | M        | Test the display of additional details such as food safety guidelines or handling instructions and ensure that it provides necessary information for users. |

### 6.7. Purchase Food Item (PF)

#### 6.7.1. Subfeatures to be tested

#### 6.7.1.1. Browsing Available Food Items (PF.BAFI)
Ensure users can browse through the list of available food items for purchase on the platform.

#### 6.7.1.2. Adding Items to Cart (PF.AIC)
Test the functionality that allows users to add food items to their cart for purchase.

#### 6.7.1.3. Viewing Cart and Editing Items (PF.VCE)
Verify that users can view their cart, remove items, or change quantities before proceeding to checkout.

#### 6.7.1.4. Checkout Process (PF.CHP)
Test the checkout process, including entering delivery details, selecting payment method, and confirming the order.

### 6.7.2. Test Cases
Here list all the related test cases for this feature

### Browsing Available Food Items (PF.BAFI)

| TC ID      | Requirements | Priority | Scenario Description                                                                 |
|------------|--------------|----------|--------------------------------------------------------------------------------------|
| PF.BAFI.01 | 3.7.1        | H        | Navigate to the food items section and verify that all available food items for purchase are listed with relevant details. |

### Adding Items to Cart (PF.AIC)

| TC ID      | Requirements | Priority | Scenario Description                                                                 |
|------------|--------------|----------|--------------------------------------------------------------------------------------|
| PF.AIC.01  | 3.7.2        | H        | Select a food item and add it to the cart, then verify that the item is successfully added and reflected in the cart. |
| PF.AIC.02  | 3.7.2        | M        | Test adding multiple food items to the cart and ensure that all items are correctly displayed with their respective quantities. |

### Viewing Cart and Editing Items (PF.VCE)

| TC ID      | Requirements | Priority | Scenario Description                                                                 |
|------------|--------------|----------|--------------------------------------------------------------------------------------|
| PF.VCE.01  | 3.7.3        | H        | Navigate to the cart page, verify that all items added to the cart are displayed, and test the functionality to remove items or change quantities. |
| PF.VCE.02  | 3.7.3        | M        | Edit the quantity of items in the cart and ensure that the total amount is updated accordingly. |

### Checkout Process (PF.CHP)

| TC ID      | Requirements | Priority | Scenario Description                                                                 |
|------------|--------------|----------|--------------------------------------------------------------------------------------|
| PF.CHP.01  | 3.7.4        | H        | Proceed to checkout from the cart page, enter valid delivery details, and verify that the checkout process completes successfully. |
| PF.CHP.02  | 3.7.4        | M        | Test the checkout process with invalid or incomplete delivery details and verify that appropriate error messages are displayed, prompting the user to correct the information. |

### Order History and Tracking (PF.OHT)

| TC ID      | Requirements | Priority | Scenario Description                                                                 |
|------------|--------------|----------|--------------------------------------------------------------------------------------|
| PF.OHT.01  | 3.7.5        | H        | Navigate to the order history section and verify that all past orders are listed, along with relevant details such as order date, items purchased, and status. |
| PF.OHT.02  | 3.7.5        | M        | Test the order tracking feature by selecting a past order and verifying that the status is updated accurately (e.g., "Processing," "Shipped," "Delivered"). |

### 6.8. Recommendation System (RC)

#### 6.8.1. Subfeatures to be tested

#### 6.8.1.1. Input Handling
Ensure that the system correctly captures user inputs related to allergy warning, food provider, description, price, and quantity.

#### 6.8.1.2. Flask Interaction
Validate that the system can successfully send requests to the Flask-server and retrieve recommendation data.

#### 6.8.1.3. Recommendation Display
Confirm that the retrieved recommendations are parsed and displayed accurately with all necessary details, such as title, allergy warning, date, description, expiry, food type, photos, price, and quantity.

#### 6.8.1.4. Navigation to Purchase
Verify that the "Buy" button functions correctly by navigating the user to the appropriate purchase screen with the correct parameters.

### Recommendation System (RC.REC)

| TC ID      | Requirements | Priority | Scenario Description                                                                 |
|------------|--------------|----------|--------------------------------------------------------------------------------------|
| RC.REC.01  | 3.8.1        | H        | Verify that the user can input allergy warning, food provider, description, price, and quantity. |
| RC.REC.02  | 3.8.1        | H        | Verify that clicking the "RECOMMENDED FOR YOU" button sends a request to the Flask-server and retrieves recommendations. |
| RC.REC.03  | 3.8.1        | H        | Verify that the recommendations are correctly parsed and displayed with all details including title, allergy warning, date, description, expiry, food type, photos, price, and quantity. |
| RC.REC.04  | 3.8.1        | M        | Verify that the "Buy" button navigates the user to the "Buy" screen with the correct parameters. |

## 7. Detailed Test Cases

### 7.1. UR.FV.01

| TC_ID       | UR.FV.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that the registration form does not submit if mandatory fields are left empty. |
| **Requirements** | 3.1.1                                                               |
| **Priority** | High.                                                                   |
| **Estimated Time Needed** | 5 Minutes                                                 |
| **Dependency** | None                                                                  |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Leave all mandatory fields (e.g., email, password) empty.        |
|              | [A02] Verify that the registration form does not submit.                |
| **Cleanup** | Refresh the registration page.                                           |

### 7.2. UR.FV.02

| TC_ID       | UR.FV.02                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To validate the email field format during registration.                  |
| **Requirements** | 3.1.1                                                               |
| **Priority** | High.                                                                   |
| **Estimated Time Needed** | 3 Minutes                                                 |
| **Dependency** | None                                                                  |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter an invalid email address format (e.g., missing '@' symbol) in the email field. |
|              | [A02] Verify that an error message is displayed indicating an invalid email format. |
| **Cleanup** | Refresh the registration page.                                           |

### 7.3. UR.FV.03

| TC_ID       | UR.FV.03                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that registration fails when attempting to register with an email address that already exists in the system. |
| **Requirements** | 3.1.1                                                               |
| **Priority** | High.                                                                   |
| **Estimated Time Needed** | 5 Minutes                                                 |
| **Dependency** | A registered email address in the system.                              |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter an email address that is already registered in the system.  |
|              | [A02] Fill in other required fields.                                     |
|              | [A03] Attempt to submit the registration form.                           |
|              | [V01] Verify that an error message is displayed indicating that the email address is already in use. |
| **Cleanup** | Delete the newly created user account if registration succeeds erroneously. |

### 7.4. UR.FV.04

| TC_ID       | UR.FV.04                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that the password and confirm password fields must match during registration. |
| **Requirements** | 3.1.1                                                               |
| **Priority** | High.                                                                   |
| **Estimated Time Needed** | 3 Minutes                                                 |
| **Dependency** | None                                                                  |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter a password in the password field.                           |
|              | [A02] Enter a different value in the confirm password field.             |
|              | [V01] Verify that an error message is displayed indicating password mismatch. |
| **Cleanup** | None                                                                     |

### 7.5. UR.FV.05

| TC_ID       | UR.FV.05                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that the terms and conditions must be accepted during registration. |
| **Requirements** | 3.1.1                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 3 Minutes                                                 |
| **Dependency** | None                                                                  |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Fill in all required fields, except for accepting the terms and conditions. |
|              | [V01] Verify that an error message is displayed indicating the need to accept the terms and conditions. |
| **Cleanup** | None                                                                     |

### 7.6. UR.FV.06

| TC_ID       | UR.FV.06                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that special characters in name and other fields are handled appropriately during registration. |
| **Requirements** | 3.1.1                                                               |
| **Priority** | Low                                                                     |
| **Estimated Time Needed** | 5 Minutes                                                 |
| **Dependency** | Navigate to the registration page.                                    |
| **Setup** | An admin user should be created.                                           |
| **Procedure** | [A01] Enter special characters (e.g., !@#$%) in the name and other fields. |
|              | [A02] Fill in other required fields.                                    |
|              | [V01] Verify that an error message is displayed indicating invalid characters. |
| **Cleanup** | None                                                                     |


### 7.7. UR.EAV.01

| TC_ID       | UR.EAV.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Verify that the email field rejects email addresses without the '@' symbol. |
| **Requirements** | 3.1.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 3 Minutes                                                  |
| **Dependency** | None                                                                   |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter an email address without the '@' symbol.                   |
|              | [V01] Verify that an error message is displayed indicating the absence of the '@' symbol. |
| **Cleanup** | None                                                                     |

### 7.8. UR.EAV.02

| TC_ID       | UR.EAV.02                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Ensure that the email field requires a valid domain name (e.g., '.com', '.org'). |
| **Requirements** | 3.1.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 3 Minutes                                                  |
| **Dependency** | None                                                                   |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter an email address without a valid domain name.              |
|              | [V01] Verify that an error message is displayed indicating the absence of a valid domain name. |
| **Cleanup** | None                  

### 7.9. UR.EAV.03

| TC_ID       | UR.EAV.03                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Check that the email field rejects email addresses with invalid characters (e.g., spaces). |
| **Requirements** | 3.1.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 3 Minutes                                                  |
| **Dependency** | None                                                                   |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter an email address with invalid characters (e.g., spaces).   |
|              | [V01] Verify that an error message is displayed indicating the presence of invalid characters. |
| **Cleanup** | None                                                                     |

### 7.10. UR.EAV.04

| TC_ID       | UR.EAV.04                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that the system handles passwords with repeating characters or patterns appropriately. |
| **Requirements** | 3.1.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Existing user with the same email address in the system.              |
| **Setup** | Navigate to the registration page.                                         |
| **Procedure** | [A01] Enter an email address that is already registered in the system. |
|              | [V01] Verify that an error message is displayed indicating that the email address is already in use. |
| **Cleanup** | None                                                                     |
                                                   

### 7.11. UL.UV.01

| TC_ID       | UL.UV.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Ensure that a valid username containing alphanumeric characters only can be entered. |
| **Requirements** | 3.2.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Username field on the login page.                                     |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a valid username containing only alphanumeric characters.  |
|              | [V01] Verify that the username is accepted without any errors.          |
| **Cleanup** | None                                                                     |

### 7.12. UL.UV.02

| TC_ID       | UL.UV.02                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Ensure that a valid username containing alphanumeric characters only can be entered. |
| **Requirements** | 3.2.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Username field on the login page.                                     |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a valid username containing only alphanumeric characters.  |
|              | [V01] Verify that the username is accepted without any errors.          |
| **Cleanup** | None                                                                     |

### 7.13. UL.UV.03

| TC_ID       | UL.UV.03                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Attempt to enter a username with leading or trailing spaces.             |
| **Requirements** | 3.2.1                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Username field on the login page.                                     |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a username with leading or trailing spaces.                |
|              | [V01] Verify that the username field trims the spaces and accepts the input without errors. |
| **Cleanup** | None                                                                     |
