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
8. **Test Results**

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

### 7.14. UL.PV.01

| TC_ID       | UL.PV.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Enter a strong password containing a mix of uppercase letters, lowercase letters, numbers, and special characters. |
| **Requirements** | 3.2.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Password field on the login page.                                     |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a strong password meeting all complexity requirements.     |
|              | [V01] Verify that the password is accepted without any errors.          |
| **Cleanup** | None                                                                     |

### 7.15. UL.PV.02

| TC_ID       | UL.PV.02                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Enter a weak password with fewer than 8 characters.                      |
| **Requirements** | 3.2.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | None                                                                   |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a weak password with fewer than 8 characters.              |
|              | [V01] Verify that the password field rejects the input and displays an error message. |
| **Cleanup** | None                                                                     |

### 7.16. UL.PV.03

| TC_ID       | UL.PV.03                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Attempt to enter a password containing only letters (no numbers or special characters). |
| **Requirements** | 3.2.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Password field on the login page.                                     |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a password containing only letters.                        |
|              | [V01] Verify that the password field rejects the input and displays an error message. |
| **Cleanup** | None                                                                     |

### 7.17. UL.LA.01

| TC_ID       | UL.LA.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Attempt to log in with valid username and password credentials.          |
| **Requirements** | 3.2.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Login page with username and password fields.                         |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter valid username and password credentials.                   |
|              | [V01] Verify successful login and access to the user dashboard.         |
| **Cleanup** | None                                                                     |

### 7.18. UL.LA.02

| TC_ID       | UL.LA.02                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Try to log in with an invalid username and valid password.               |
| **Requirements** | 3.2.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Login page with username and password fields.                         |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter an invalid username and a valid password.                  |
|              | [V01] Verify that the login attempt fails and the system displays an error message. |
| **Cleanup** | None                                                                     |

### 7.19. UL.LA.03

| TC_ID       | UL.LA.03                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To verify that the system protects against SQL injection attacks in the username field. |
| **Requirements** | 3.2.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Login page with username and password fields.                         |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a valid username and an incorrect password.                |
|              | [V01] Verify that the login attempt fails and the system displays an error message. |
| **Cleanup** | None                                                                     |

### 7.20. UL.EH.01

| TC_ID       | UL.EH.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Attempt to log in with no username provided.                             |
| **Requirements** | 3.2.4                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Login page with username and password fields.                         |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Leave the username field blank.                                  |
|              | [V01] Verify that the login attempt fails and the system prompts the user to enter a username. |
| **Cleanup** | None                                                                     |

### 7.21. UL.EH.02

| TC_ID       | UL.EH.02                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Try to log in with no password provided.                                 |
| **Requirements** | 3.2.4                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | None                                                                   |
| **Setup** | Navigate to the login page.                                                |
| **Procedure** | [A01] Enter a valid username but leave the password field blank.       |
|              | [V01] Verify that the login attempt fails and the system prompts the user to enter a password. |
| **Cleanup** | None                                                                     |

### 7.22. UL.EH.03

| TC_ID       | UL.EH.03                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | Attempt to log in with incorrect username and password combinations.     |
| **Requirements** | 3.2.4                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Valid user account credentials.                                       |
| **Setup** | Ensure valid user account credentials are available.                       |
| **Procedure** | [A01] Enter incorrect username and password combinations.              |
|              | [V01] Verify that the login attempt fails and the system displays an error message indicating invalid credentials. |
| **Cleanup** | None                                                                     |

### 7.23. FP.IV.01

| TC_ID       | FP.IV.01                                                                 |
|-------------|--------------------------------------------------------------------------|
| **Purpose** | To ensure the system prevents submission of a food posting with blank required fields. |
| **Requirements** | 3.3.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 10 Minutes                                                 |
| **Dependency** | Food posting feature with input validation.                           |
| **Setup** | Access the food posting form.                                              |
| **Procedure** | [A01] Leave all required fields blank.                                  |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the system displays error messages indicating the required fields must be filled. |
| **Cleanup** | None                                                                     |

### 7.24. FP.IV.02

| TC_ID       | FP.IV.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that the system rejects input with invalid characters in the quantity field. |
| **Requirements** | 3.3.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | Food posting feature with input validation.                           |
| **Setup** | Access the food posting form.                                              |
| **Procedure** | [A01] Enter symbols (e.g., !@#$%) in the quantity field.               |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the system displays an error message indicating invalid input in the quantity field. |
| **Cleanup** | None                                                                     |

### 7.25. FP.IV.03

| TC_ID       | FP.IV.03                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure the system prevents posting expired food by rejecting past expiration dates. |
| **Requirements** | 3.3.1                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Food posting feature with input validation.                           |
| **Setup** | Access the food posting form.                                              |
| **Procedure** | [A01] Enter a past date as the expiration date.                        |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the system displays an error message indicating that the expiration date must be in the future. |
| **Cleanup** | None                                                                     |

### 7.26. FP.GI.01

| TC_ID       | FP.GI.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify if the system accurately displays the location on the map when provided with valid geolocation coordinates. |
| **Requirements** | 3.3.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Geolocation integration feature.                                      |
| **Setup** | Access the food posting form with geolocation integration enabled.         |
| **Procedure** | [A01] Provide valid geolocation coordinates.                           |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the system accurately displays the location on the map. |
| **Cleanup** | None                                                                     |

### 7.27. FP.GI.02

| TC_ID       | FP.GI.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure the system handles errors gracefully when provided with invalid geolocation coordinates. |
| **Requirements** | 3.3.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Geolocation integration feature                                       |
| **Setup** | Access the food posting form with geolocation integration enabled.         |
| **Procedure** | [A01] Enter invalid geolocation coordinates.                           |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the system provides appropriate feedback to the user regarding the error. |
| **Cleanup** | None                                                                     |


### 7.28. FP.EDH.01

| TC_ID       | FP.EDH.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure that the system accepts food postings with future expiration dates. |
| **Requirements** | 3.3.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 minutes                                                 |
| **Dependency** | Expiration date handling feature.                                     |
| **Setup** | Access the food posting form.                                              |
| **Procedure** | [A01] Enter a future expiration date for the food item.                |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the listing is accepted and displayed on the platform. |
| **Cleanup** | None                                                                     |

### 7.29. FP.EDH.02

| TC_ID       | FP.EDH.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that the system rejects food postings with expired expiration dates. |
| **Requirements** | 3.3.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 minutes                                                 |
| **Dependency** | Expiration date handling feature.                                     |
| **Setup** | Access the food posting form.                                              |
| **Procedure** | [A01] Enter an expired expiration date for the food item.              |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the system displays an error message indicating the expiration date has passed and rejects the posting. |
| **Cleanup** | None                                                                     |


### 7.30. FP.IU.01

| TC_ID       | FP.IU.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure that uploaded images of food items are displayed correctly in the listing. |
| **Requirements** | 3.3.4                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Image upload feature, food item listing functionality.                |
| **Setup** | Access the food posting form.                                              |
| **Procedure** | [A01] Upload an image of the food item.                                |
|              | [A02] Submit the form.                                                  |
|              | [V01] Verify that the uploaded image is displayed correctly in the listing. |
| **Cleanup** | None                                                                     |

### 7.31. FP.IU.02

| TC_ID       | FP.IU.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To test the compatibility of uploading images with various file formats and sizes. |
| **Requirements** | 3.3.4                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 20 minutes                                                 |
| **Dependency** | Image upload feature.                                                 |
| **Setup** | Access the image upload functionality.                                     |
| **Procedure** | [A01] Upload images of different file formats (e.g., JPEG, PNG).       |
|              | [A02] Upload images of different sizes (small, medium, large).          |
|              | [V01] Verify that all uploaded images are accepted and displayed correctly in the listing. |
| **Cleanup** | None                                                                     |

### 7.32. UF.FVA.01

| TC_ID       | UF.FVA.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure that updating a food post with blank required fields is rejected by the system. |
| **Requirements** | 3.4.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Update food post feature with input validation.                       |
| **Setup** | Access the food post update form.                                          |
| **Procedure** | [A01] Leave all required fields blank in the update form.              |
|              | [A02] Submit the form to update the food post.                          |
|              | [V01] Verify that the system displays error messages indicating the required fields must be filled. |
| **Cleanup** | None                                                                     |


### 7.33. UF.FVA.02

| TC_ID       | UF.FVA.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure that the system prevents the entry of invalid characters (e.g., symbols) in the quantity field during an update. |
| **Requirements** | 3.4.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Update food post feature with input validation.                       |
| **Setup** | Access the food post update form.                                          |
| **Procedure** | [A01] Enter symbols (e.g., !@#$%) in the quantity field during the update. |
|              | [A02] Submit the form to update the food post.                          |
|              | [V01] Verify that the system displays an error message indicating invalid input in the quantity field. |
| **Cleanup** | None                                                                     |

### 7.34. UF.FVA.03

| TC_ID       | UF.FVA.03                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that the system rejects updating a food post with a past expiration date. |
| **Requirements** | 3.4.1                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Update food post feature with expiration date validation.             |
| **Setup** | Access the food post update form.                                          |
| **Procedure** | [A01] Set the expiration date of the food post to a past date.         |
|              | [A02] Submit the form to update the food post.                          |
|              | [V01] Verify that the system displays an error message indicating the expiration date must be in the future. |
| **Cleanup** | None                                                                     |

### 7.35. UF.QU.01

| TC_ID       | UF.QU.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that updating the quantity of a food item in a posted listing accurately reflects the changes. |
| **Requirements** | 3.4.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 20 minutes                                                 |
| **Dependency** | Quantity update feature in the update food post functionality.        |
| **Setup** | Access the update form for a posted listing.                               |
| **Procedure** | [A01] Change the quantity of the food item in the listing.             |
|              | [A02] Submit the form to update the listing.                            |
|              | [V01] Verify that the changes in quantity are accurately reflected in the updated listing. |
| **Cleanup** | None                                                                     |

### 7.36. UF.QU.02

| TC_ID       | UF.QU.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To ensure that the system rejects the update when attempting to set the quantity to a negative value. |
| **Requirements** | 3.4.2                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Quantity update feature validation.                                   |
| **Setup** | Access the update form for a posted listing.                               |
| **Procedure** | [A01] Attempt to update the quantity with a negative value.            |
|              | [A02] Submit the form to update the listing.                            |
|              | [V01] Verify that the system displays an error message indicating that the quantity cannot be negative. |
| **Cleanup** | None                                                                     |

### 7.37. UF.EDU.01

| TC_ID       | UF.EDU.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that modifying the expiration date of a food item in a posted listing correctly saves the updated date. |
| **Requirements** | 3.4.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 20 minutes                                                 |
| **Dependency** | Expiration date update feature in the update food post functionality. |
| **Setup** | Access the update form for a posted listing.                               |
| **Procedure** | [A01] Modify the expiration date of the food item in the listing.      |
|              | [A02] Submit the form to update the listing.                            |
|              | [V01] Verify that the updated expiration date is saved correctly in the listing details. |
| **Cleanup** | None                                                                     |

### 7.38. UF.EDU.02

| TC_ID       | UF.EDU.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that User A can rate User B with a valid rating, and the rating is successfully recorded. |
| **Requirements** | 3.4.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Rating system functionality.                                          |
| **Setup** | Access the rating functionality.                                           |
| **Procedure** | [A01] User A rates User B with a valid rating (e.g., 4 out of 5 stars). |
|              | [V01] Verify that the rating is successfully recorded for User B.       |
| **Cleanup** | None                                                                     |

### 7.39. RF.RS.02

| TC_ID       | RF.RS.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that User A can rate User B with a valid rating, and the rating is successfully recorded. |
| **Requirements** | 3.5.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Rating system functionality.                                          |
| **Setup** | Access the rating interface for User B.                                    |
| **Procedure** | [A01] User A rates User B with a valid rating (e.g., 4 out of 5 stars). |
|              | [V01] Verify that the rating is successfully recorded for User B.       |
| **Cleanup** | None                                                                     |

### 7.40. RF.CS.01

| TC_ID       | RF.CS.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that User A can submit a comment along with a rating for User B's profile, and the comment is accurately displayed. |
| **Requirements** | 3.5.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Commenting system integration with rating feature.                    |
| **Setup** | Access the rating and commenting interface for User B's profile.           |
| **Procedure** | [A01] User A submits a comment along with a rating for User B's profile. |
|              | [V01] Verify that the comment is displayed accurately alongside the rating on User B's profile. |
| **Cleanup** | None                                                                     |

### 7.41. RF.RD.01

| TC_ID       | RF.RD.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that User B can view their profile and see all received ratings accurately displayed, along with any associated comments. |
| **Requirements** | 3.5.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Rating display integration with user profiles.                        |
| **Setup** | Access User B's profile.                                                   |
| **Procedure** | [A01] User B views their profile to check for displayed ratings and comments. |
|              | [V01] Verify that all received ratings are accurately displayed, along with any associated comments. |
| **Cleanup** | None                                                                     |

### 7.42. FS.BAF.01

| TC_ID       | FS.BAF.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To navigate to the food items section and verify that all available food items are listed with relevant details. |
| **Requirements** | 3.6.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Food items listing feature.                                           |
| **Setup** | Access the food items section.                                             |
| **Procedure** | [A01] Navigate to the food items section.                              |
|              | [V01] Verify that all available food items are listed with relevant details such as name, description, and availability status. |
| **Cleanup** | None                                                                     |

### 7.43. FS.FSO.01

| TC_ID       | FS.FSO.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To apply filters based on food type, quantity, location, and dietary preferences and verify that the displayed food items match the selected criteria. |
| **Requirements** | 3.6.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 25 minutes                                                 |
| **Dependency** | Filtering and sorting feature in the food items section.              |
| **Setup** | Access the food items section with a variety of items.                     |
| **Procedure** | [A01] Apply filters based on food type, quantity, location, and dietary preferences. |
|              | [V01] Verify that only food items matching the selected criteria are displayed. |
| **Cleanup** | None                                                                     |

### 7.44. FS.FSO.02

| TC_ID       | FS.FSO.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To test sorting options such as alphabetical order, quantity, and expiration date, and ensure that the food items are sorted correctly. |
| **Requirements** | 3.6.2                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Geolocation integration feature.                                      |
| **Setup** | Access the food items section with a variety of items.                     |
| **Procedure** | [A01] Apply sorting options such as alphabetical order, quantity, and expiration date. |
|              | [V01] Verify that the food items are sorted correctly according to the selected criteria. |
| **Cleanup** | None                                                                     |

### 7.45. FS.VFD.01

| TC_ID       | FS.VFD.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To click on a food item and view its details, verifying that all relevant information, including description, quantity, expiration date, and donor information, is displayed accurately. |
| **Requirements** | 3.6.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Food item details display feature.                                    |
| **Setup** | Navigate to the food items section with available items.                   |
| **Procedure** | [A01] Click on a food item to view its details.                        |
|              | [V01] Verify that the description, quantity, expiration date, and donor information are displayed accurately. |
| **Cleanup** | None                                                                     |

### 7.46. FS.VFD.02

| TC_ID       | FS.VFD.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To test the display of additional details such as food safety guidelines or handling instructions and ensure that it provides necessary information for users. |
| **Requirements** | 3.6.3                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Food item details display feature.                                    |
| **Setup** | Navigate to the food items section with available items.                   |
| **Procedure** | [A01] Click on a food item to view its details.                        |
|              | [A02] Check for additional details such as food safety guidelines or handling instructions. |
|              | [V01] Verify that the necessary information is provided to users.       |
| **Cleanup** | None                                                                     |

### 7.47. PF.BAFI.01

| TC_ID       | PF.BAFI.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To navigate to the food items section and verify that all available food items for purchase are listed with relevant details. |
| **Requirements** | 3.7.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Food items browsing feature.                                          |
| **Setup** | Access the food items section.                                             |
| **Procedure** | [A01] Navigate to the food items section.                              |
|              | [V01] Verify that all available food items for purchase are listed with relevant details. |
| **Cleanup** | None                                                                     |

### 7.48. PF.AIC.01

| TC_ID       | PF.AIC.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To select a food item and add it to the cart, then verify that the item is successfully added and reflected in the cart. |
| **Requirements** | 3.7.2                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 10 minutes                                                 |
| **Dependency** | Cart functionality, food item selection.                              |
| **Setup** | Access the food items section.                                             |
| **Procedure** | [A01] Select a food item.                                              |
|              | [A02] Add the selected item to the cart.                                |
|              | [V01] Verify that the item is added to the cart and reflected accurately. |
| **Cleanup** | None                                                                     |


### 7.49. PF.AIC.02

| TC_ID       | PF.AIC.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To test adding multiple food items to the cart and ensure that all items are correctly displayed with their respective quantities. |
| **Requirements** | 3.7.2                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Cart functionality, food item selection.                              |
| **Setup** | Access the food items section.                                             |
| **Procedure** | [A01] Select multiple food items.                                      |
|              | [A02] Add the selected items to the cart.                               |
|              | [V01] Verify that all selected items are added to the cart with their respective quantities accurately. |
| **Cleanup** | None                                                                     |

### 7.50. PF.VCE.01

| TC_ID       | PF.VCE.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To navigate to the cart page, verify that all items added to the cart are displayed, and test the functionality to remove items or change quantities. |
| **Requirements** | 3.7.3                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Cart functionality, item removal, quantity editing.                   |
| **Setup** | Add items to the cart.                                                     |
| **Procedure** | [A01] Navigate to the cart page.                                       |
|              | [A02] Verify that all added items are displayed in the cart.            |
|              | [A03] Test the functionality to remove items from the cart.             |
|              | [A04] Test the functionality to change the quantity of items.           |
|              | [V01] Verify that the cart updates accurately and reflects the changes in item quantities and presence. |
| **Cleanup** | None                                                                     |


### 7.51. PF.VCE.02

| TC_ID       | PF.VCE.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To edit the quantity of items in the cart and ensure that the total amount is updated accordingly. |
| **Requirements** | 3.7.3                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 10 minutes                                                 |
| **Dependency** | Cart functionality, quantity editing.                                 |
| **Setup** | Add items to the cart.                                                     |
| **Procedure** | [A01] Navigate to the cart page.                                       |
|              | [A02] Edit the quantity of one or more items in the cart.               |
|              | [V01] Verify that the total amount is updated to reflect the changes in quantity. |
| **Cleanup** | None                                                                     |

### 7.52. PF.CHP.01

| TC_ID       | PF.CHP.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To proceed to checkout from the cart page, enter valid delivery details, and verify that the checkout process completes successfully. |
| **Requirements** | 3.7.4                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 20 Minutes                                                 |
| **Dependency** | Cart functionality, checkout process.                                 |
| **Setup** | Add items to the cart.                                                     |
| **Procedure** | [A01] Navigate to the cart page.                                       |
|              | [A02] Proceed to checkout.                                              |
|              | [A03] Enter valid delivery details (e.g., address, contact information). |
|              | [A04] Complete the checkout process.                                    |
|              | [V01] Verify that the checkout process completes successfully and the order is confirmed. |
| **Cleanup** | None                                                                     |

### 7.53. PF.CHP.02

| TC_ID       | PF.CHP.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To test the checkout process with invalid or incomplete delivery details and verify that appropriate error messages are displayed, prompting the user to correct the information. |
| **Requirements** | 3.7.4                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Cart functionality, checkout process.                                 |
| **Setup** | Add items to the cart.                                                     |
| **Procedure** | [A01] Navigate to the cart page.                                       |
|              | [A02] Proceed to checkout.                                              |
|              | [A03] Enter invalid or incomplete delivery details.                     |
|              | [A04] Attempt to complete the checkout process.                         |
|              | [V01] Verify that appropriate error messages are displayed, prompting the user to correct the information. |
| **Cleanup** | None                                                                     |

### 7.54. PF.OC.01

| TC_ID       | PF.OC.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that an order confirmation message or email is received after completing the checkout process, containing details of the purchased items and delivery information. |
| **Requirements** | 3.7.5                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 10 Minutes                                                 |
| **Dependency** | Checkout process, email notification system.                          |
| **Setup** | Successfully complete the checkout process.                                |
| **Procedure** | [A01] Complete the checkout process by providing valid delivery details. |
|              | [A02] Wait for the confirmation message or email to be received.        |
|              | [V01] Verify that an order confirmation message or email is received containing accurate details of the purchased items and delivery information. |
| **Cleanup** | None                                                                     |

### 7.55. PF.OHT.01

| TC_ID       | PF.OHT.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To verify that the order history section lists all past orders with relevant details such as order date, items purchased, and status. |
| **Requirements** | 3.7.6                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 10 minutes                                                 |
| **Dependency** | Order history feature, database.                                      |
| **Setup** | Navigate to the order history section.                                     |
| **Procedure** | [A01] Navigate to the order history section.                           |
|              | [V01] Verify that all past orders are listed with relevant details such as order date, items purchased, and status. |
| **Cleanup** | None                                                                     |

### 7.56. PF.OHT.02

| TC_ID       | PF.OHT.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | To test the order tracking feature by selecting a past order and verifying that the status is updated accurately. |
| **Requirements** | 3.7.6                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 10 Minutes                                                 |
| **Dependency** | Order tracking feature, database.                                     |
| **Setup** | Access the order tracking feature in the order history section.            |
| **Procedure** | [A01] Select a past order from the order history.                      |
|              | [A02] Check the order status.                                           |
|              | [V01] Verify that the status displayed is accurate and corresponds to the current status of the order (e.g., "Processing," "Shipped," "Delivered"). |
| **Cleanup** | None                                                                     |


### 7.57. RC.REC.01

| TC_ID       | RC.REC.01                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | Verify that the user can input allergy warning, food provider, description, price, and quantity. |
| **Requirements** | 3.8.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 5 Minutes                                                  |
| **Dependency** | User input form components.                                           |
| **Setup** | Access the recommendation system form and locate the relevant input fields. |
| **Procedure** | [A01] Enter valid values into the fields for allergy warning, food provider, description, price, and quantity. |
|              | [A02] Check that the input values are correctly displayed in the form.  |
|              | [V01] Ensure that the input values are properly saved and that there are no errors or missing information in the form fields. |
| **Cleanup** | None                                                                     |

### 7.58. RC.REC.02

| TC_ID       | RC.REC.02                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | Verify that clicking the "RECOMMENDED FOR YOU" button sends a request to the Flask-server and retrieves recommendations. |
| **Requirements** | 3.8.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 10 Minutes                                                 |
| **Dependency** | User input form components.                                           |
| **Setup** | Ensure the recommendation form is filled out with valid data. The network and Flask-server should be accessible. |
| **Procedure** | [A01] Click the "RECOMMENDED FOR YOU" button.                          |
|              | [A02] Monitor the network request to ensure it is sent to the correct API endpoint. |
|              | [V02] Check that the recommendations are displayed on the screen after the Flask-Server response is received. |
| **Cleanup** | None                                                                     |

### 7.59. RC.REC.03

| TC_ID       | RC.REC.03                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | Verify that the recommendations are correctly parsed and displayed with all details including title, allergy warning, date, description, expiry, food type, photos, price, and quantity. |
| **Requirements** | 3.8.1                                                               |
| **Priority** | High                                                                    |
| **Estimated Time Needed** | 15 Minutes                                                 |
| **Dependency** | Flask-server response structure, recommendation display components.   |
| **Setup** | Ensure the system has valid recommendation data available through the Flask-Server. |
| **Procedure** | [A01] Send a request to the Flask-server to fetch recommendations.     |
|              | [A02] Ensure that the Flask-server response is correctly received.      |
|              | [A03] Verify that the data is parsed and mapped to the display components. |
|              | [V01] Confirm that each recommendation item is displayed with all details: title, allergy warning, date, description, expiry, food type, photos, price, and quantity. |
|              | [V02] Check the visual and functional correctness of each detail displayed (e.g., photos are loaded, text fields are accurate). |
| **Cleanup** | None                                                                     |


### 7.60. RC.REC.04

| TC_ID       | RC.REC.04                                                                 |
|-------------|---------------------------------------------------------------------------|
| **Purpose** | Verify that the "Buy" button navigates the user to the "Buy" screen with the correct parameters. |
| **Requirements** | 3.8.1                                                               |
| **Priority** | Medium                                                                  |
| **Estimated Time Needed** | 10 Minutes                                                 |
| **Dependency** | Navigation component, "Buy" screen, recommendation data.              |
| **Setup** | Ensure there are recommendations displayed with the "Buy" button available for each item. |
| **Procedure** | [A01] Click the "Buy" button on a recommendation item.                 |
|              | [A02] Observe the navigation event triggered by the button click.       |
|              | [A03] Inspect the parameters passed to the "Buy" screen.                |
|              | [V01] Confirm that the user is navigated to the "Buy" screen.           |
|              | [V02] Verify that the parameters (e.g., postId, storeName, storeAddress) are correct and match the selected recommendation item. |
| **Cleanup** | None                                                                     |


# 8.0. Test Results

| TC_ID     | Test Case Summary | Result | Comments |
|-----------|--------------------|--------|----------|
| UL.UV.01  | Ensure that a valid username containing alphanumeric characters only can be entered. | Pass | Username accepted correctly |
| UL.UV.02  | Ensure that a valid username containing alphanumeric characters only can be entered. | Pass | Username accepted correctly |
| UL.UV.03  | Attempt to enter a username with leading or trailing spaces. | Pass | Username with spaces handled correctly |
| UL.PV.01  | Enter a strong password containing a mix of uppercase letters, lowercase letters, numbers, and special characters. | Pass | Strong password accepted |
| UL.PV.02  | Enter a weak password with fewer than 8 characters. | Pass | Weak password rejected |
| UL.PV.03  | Attempt to enter a password containing only letters (no numbers or special characters). | Pass | Password with only letters rejected |
| UL.LA.01  | Attempt to log in with valid username and password credentials. | Pass | Login successful with valid credentials |
| UL.LA.02  | Try to log in with an invalid username and valid password. | Pass | Login failed with invalid username |
| UL.LA.03  | To verify that the system protects against SQL injection attacks in the username field. | Pass | SQL injection protected |
| UL.EH.01  | Attempt to log in with no username provided. | Pass | Login failed without username |
| UL.EH.02  | Try to log in with no password provided. | Pass | Login failed without password |
| UL.EH.03  | Attempt to log in with incorrect username and password combinations. | Pass | Login failed with incorrect credentials |
| FP.IV.01  | To ensure the system prevents submission of a food posting with blank required fields. | Pass | Submission with blank fields rejected |
| FP.IV.02  | To verify that the system rejects input with invalid characters in the quantity field. | Pass | Invalid characters in quantity rejected |
| FP.IV.03  | To ensure the system prevents posting expired food by rejecting past expiration dates. | Pass | Expired food posting rejected |
| FP.GI.01  | To verify if the system accurately displays the location on the map when provided with valid geolocation coordinates. | Pass | Valid geolocation displayed correctly |
| FP.GI.02  | To ensure the system handles errors gracefully when provided with invalid geolocation coordinates. | Pass | Invalid geolocation handled correctly |
| FP.EDH.01 | To ensure that the system accepts food postings with future expiration dates. | Pass | Future expiration date accepted |
| FP.EDH.02 | To verify that the system rejects food postings with expired expiration dates. | Pass | Expired food posting rejected |
| FP.IU.01  | To ensure that uploaded images of food items are displayed correctly in the listing. | Pass | Uploaded images displayed correctly |
| FP.IU.02  | To test the compatibility of uploading images with various file formats and sizes. | Pass | Images with various formats and sizes accepted |
| UF.FVA.01 | To ensure that updating a food post with blank required fields is rejected by the system. | Pass | Update with blank fields rejected |
| UF.FVA.02 | To ensure that the system prevents the entry of invalid characters (e.g., symbols) in the quantity field during an update. | Pass | Invalid characters in quantity during update rejected |
| UF.FVA.03 | To verify that the system rejects updating a food post with a past expiration date. | Pass | Update with past expiration date rejected |
| UF.QU.01  | To verify that updating the quantity of a food item in a posted listing accurately reflects the changes. | Pass | Quantity update reflected correctly |
| UF.QU.02  | To ensure that the system rejects the update when attempting to set the quantity to a negative value. | Pass | Negative quantity update rejected |
| UF.EDU.01 | To verify that modifying the expiration date of a food item in a posted listing correctly saves the updated date. | Pass | Expiration date updated correctly |
| UF.EDU.02 | To verify that User A can rate User B with a valid rating, and the rating is successfully recorded. | Pass | Valid rating recorded successfully |
| RF.RS.02  | To verify that User A can rate User B with a valid rating, and the rating is successfully recorded. | Pass | Valid rating recorded successfully |
| RF.CS.01  | To verify that User A can submit a comment along with a rating for User B's profile, and the comment is accurately displayed. | Pass | Comment with rating displayed correctly |
| RF.RD.01  | To verify that User B can view their profile and see all received ratings accurately displayed, along with any associated comments. | Pass | Ratings and comments displayed correctly |
| FS.BAF.01 | To navigate to the food items section and verify that all available food items are listed with relevant details.| Pass | Available food items listed correctly. | 
| FS.FSO.01 | To apply filters based on food type, quantity, location, and dietary preferences and verify that the displayed food items match the selected criteria. | Pass | Filters applied and matched correctly |
| FS.FSO.02 | To test sorting options such as alphabetical order, quantity, and expiration date, and ensure that the food items are sorted correctly.   | Pass |  Sorting options applied correctly. |
| FS.VFD.01 | To click on a food item and view its details, verifying that all relevant information, including description, quantity, expiration date, and donor information, is displayed accurately. | Pass | Food item details displayed correctly |
| FS.VFD.02 | To test the display of additional details such as food safety guidelines or handling instructions and ensure that it provides necessary information for users. | Pass | Additional details displayed correctly |
| PF.BAFI.01| To navigate to the food items section and verify that all available food items for purchase are listed with relevant details. | fail | | |
| PF.AIC.01 | To select a food item and add it to the cart, then verify that the item is successfully added and reflected in the cart. | fail  | | |
| PF.AIC.02 | To test adding multiple food items to the cart and ensure that all items are correctly displayed with their respective quantities. | fail | | |
| PF.VCE.01 | To navigate to the cart page, verify that all items added to the cart are displayed, and test the functionality to remove items or change quantities. | fail | | |
| PF.VCE.02 | To edit the quantity of items in the cart and ensure that the total amount is updated accordingly. | fail | | |
| PF.CHP.01 | To proceed to checkout from the cart page, enter valid delivery details, and verify that the checkout process completes successfully. | fail | | |
| PF.CHP.02 | To test the checkout process with invalid or incomplete delivery details and verify that appropriate error messages are displayed, prompting the user to correct the information. | fail | | |
| PF.OC.01  | To verify that an order confirmation message or email is received after completing the checkout process, containing details of the purchased items and delivery information. | fail | | |
| PF.OHT.01 | To verify that the order history section lists all past orders with relevant details such as order date, items purchased, and status. | fail | | |
| PF.OHT.02 | To test the order tracking feature by selecting a past order and verifying that the status is updated accurately. | fail | | |
| RC.REC.01 | Verify that the user can input allergy warning, food provider, description, price, and quantity. | Pass | Input fields saved correctly |
| RC.REC.02 | Verify that clicking the "RECOMMENDED FOR YOU" button sends a request to the Flask-server and retrieves recommendations. | Pass | Recommendations retrieved successfully |
| RC.REC.03 | Verify that the recommendations are correctly parsed and displayed with all details including title, allergy warning, date, description, expiry, food type, photos, price, and quantity. | Pass | Recommendations displayed with all details |
| RC.REC.04 | Verify that the "Buy" button navigates the user to the "Buy" screen with the correct parameters. | Pass | Navigation to "Buy" screen with correct parameters |
