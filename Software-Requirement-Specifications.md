# Software Requirements Specification (SRS)

## 1. Introduction

### 1.1 Purpose
This document defines the software requirements for an Android application designed to help users with low English proficiency improve their language skills through lessons, quizzes, and gamified elements.

### 1.2 Scope
The application will be developed in Kotlin for Android over a 3-month lab period. It will include core features such as user registration, lesson viewing, quizzes, and progress tracking. Optional features include gamification and audio support.

## 2. Overall Description

### 2.1 Product Perspective
This is a standalone mobile application. It will use Firebase or similar services for authentication and data storage.

### 2.2 User Characteristics
- Age: 12+
- English Level: Beginner to Intermediate
- Device: Android smartphones

## 3. Functional Requirements

- **FR1**: The system shall allow users to register and log in using email/password.
- **FR2**: The system shall display a list of English lessons.
- **FR3**: The system shall allow users to take quizzes after each lesson.
- **FR4**: The system shall track and display user progress.
- **FR5**: The system shall send daily push notifications. *(Optional)*
- **FR6**: The system shall award points and badges for completed activities. *(Optional)*
- **FR7**: The system shall play audio clips for selected content. *(Optional)*
- **FR8**: The system shall allow users to share a lesson. *(Optional)*
- **FR9**: The system shall display a given lesson given a link. *(Optional)*

## 4. Non-Functional Requirements

- **NFR1**: The app shall be developed in Kotlin for Android.
- **NFR2**: The UI shall be intuitive for users with low English proficiency.
- **NFR3**: User data shall be securely stored using Firebase Authentication.
- **NFR4**: The app shall support English UI (Second Language optional depending on the country of Project Lab).

## 5. Assumptions and Constraints

- Users have Android devices with internet access.
- Development is limited to a 3-month period.
- Teachers will be teaching core concepts so students can continue by themselves.