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

