## Backend Services Documentation

## Purpose：
This document details the configuration and usage of backend services integrated into the ContraConnect application. These services support secure authentication, business logic execution, data protection, analytics, and configuration management. The backend is built on Firebase to ensure scalability, reliability, and real-time synchronization.

## Authentication
## Purpose:
Configures and manages the authentication system for ContraConnect, enabling secure user account creation, login, and identity verification for both homeowners and contractors.

## Authentication Usage
Authentication is used to:

- Verify user credentials during sign-in
- Support user account registration
- Associate authenticated users with Firestore documents
- Enforce role-based access to app features (homeowner vs. contractor)

## Authentication Methods

Email/Password Authentication:
ContraConnect uses email and password authentication provided by Firebase. This allows users to securely register, sign in, reset passwords, and manage their accounts.

## Custom Authentication Rules

There are no custom authentication providers or rules beyond standard Firebase Authentication. User roles and permissions are enforced at the database security level.

## Custom Functions

## Purpose:
Overview of custom functions used in ContraConnect, including the code and deployment process.

## Custom Function: verifyUser

## What is the Function doing:
- Imports FlutterFlow and Firebase dependencies required for a custom action.
- Defines a custom action verifyUser that:
  - Accepts a DocumentReference (userRef) pointing to a Firestore user document.
  - Updates the document by setting isVerified to true.
  - Returns a String indicating either "Success" or an error message.
- Functionally, this is a valid and minimal Firestore update operation and will work as intended if:
  - userRef points to an existing document.
  - Firestore security rules allow the update.
  - The calling context awaits the result.

```
// Automatic FlutterFlow imports
import '/backend/backend.dart';
import '/flutter_flow/flutter_flow_theme.dart';
import '/flutter_flow/flutter_flow_util.dart';
import '/custom_code/actions/index.dart'; // Imports other custom actions
import '/flutter_flow/custom_functions.dart'; // Imports custom functions
import 'package:flutter/material.dart';
// Begin custom action code
// DO NOT REMOVE OR MODIFY THE CODE ABOVE!

import 'package:cloud_firestore/cloud_firestore.dart';

Future<String> verifyUser(DocumentReference userRef) async {
  try {
    await userRef.update({'isVerified': true});
    return 'Success';
  } catch (e) {
    return 'Error: ${e.toString()}';
  }
}
```
## Summary
- The action is valid and correctly structured for FlutterFlow.
- It updates a user document’s verification state in Firestore.
- Improving error handling, return types, and audit fields will make it more robust and production-ready.


## Database Security
## Configuration:
Database security rules for ContraConnect are managed through Firebase and configured via FlutterFlow. These rules govern how authenticated users interact with Firestore data.
## Access Controls:
- Read and write permissions are enforced based on authentication state and user role
- Create and delete operations are restricted to authorized users only

## Metrics and Analytics
ContraConnect uses Firebase and Google Analytics to track application performance and user engagement. 

- Metric 1 – Registration Rate
Tracked using Google Analytics to measure successful user sign-ups.

- Metric 2 – Net Promoter Score (NPS)
Collected through an in-app survey and recorded as custom events in Google Analytics.

- Metric 3 – Daily Active Users (DAU)
Measured using Firebase Analytics to monitor overall user activity.

- Metric 4 – Click-Through Rate (CTR)
Tracked using custom analytics events to measure user progression through the core (golden path) workflow.

- Metric 5 – Goal Completion Rate
Captured by defining custom events that represent successful task or workflow completion.

- Metric 6 – Time Since Last Login
Measured using Firebase to understand user retention and engagement patterns.

## Remote Configuration

## Usage:
ContraConnect does not currently use Firebase Remote Configuration. All application behavior and feature availability are defined at build time.