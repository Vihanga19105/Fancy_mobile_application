# Fancy – Multi-Vendor E-Commerce Mobile Application

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

## Project Overview

Fancy is a Flutter-based e-commerce mobile application
designed to support small businesses in establishing
their digital presence and improving the online shopping
experience for customers.

The project aims to provide a multi-vendor marketplace
where businesses can showcase their products and
customers can conveniently explore and purchase items.

The current implementation focuses on customer shopping
features, Firebase authentication, payment integration,
profile management and administrative interfaces.

## Key Features

### Customer Features

- User registration and login
- Firebase-based authentication
- Onboarding screens
- Browse fashion products and accessories
- Product search and category filtering
- Product sorting by price and rating
- Detailed product information
- Product image viewer
- Product ratings and reviews
- Related product recommendations
- Add and remove favorite products
- Shopping cart management
- Update product quantities
- Customer profile management
- Profile image upload
- User logout

### Checkout and Payment Features

- Checkout interface
- Shipping information management
- Delivery option selection
- Order summary and total calculation
- Stripe Payment Sheet integration
- Order confirmation interface
- Local order confirmation notifications

### Order Management Interfaces

- View order history
- Filter orders by status
- View order tracking timeline
- Return request interface

### Administrator Features

- Dedicated administrator dashboard
- View registered users from Cloud Firestore
- Product statistics display
- Product ratings and reviews overview
- Administrator profile interface

## Technologies Used

| Category | Technologies |
|---|---|
| Mobile Framework | Flutter |
| Programming Language | Dart |
| Authentication | Firebase Authentication |
| Cloud Database | Cloud Firestore |
| File Storage | Firebase Storage |
| State Management | Provider |
| Payment Integration | Stripe |
| HTTP Networking | Dio |
| Notifications | Flutter Local Notifications |
| Image Selection | Image Picker |
| Typography | Google Fonts |
| Build System | Gradle |

## Programming Concepts Applied

- Object-Oriented Programming (OOP)
- Classes and Objects
- Encapsulation
- Singleton Design Pattern
- Asynchronous Programming
- Future and Async/Await
- State Management
- Reusable Widget Development
- Form Validation
- Exception Handling
- REST API Integration
- Cloud Database Integration
- Event-Driven Programming
- Separation of Concerns

## System Architecture

The application separates user interfaces, data models,
state management, reusable widgets and external services
into dedicated components.

```text
           Flutter User Interface
                     |
                     v
         Screens and Reusable Widgets
                     |
                     v
          Provider / State Management
                     |
                     v
            Data and Service Layers
                     |
        +------------+------------+
        |            |            |
        v            v            v
     Firebase    Local Data    Stripe API
```

### Firebase Services

- Firebase Authentication for user registration and login
- Cloud Firestore for user information management
- Firebase Storage for profile image storage

### Payment Integration

Stripe Payment Sheet is integrated into the checkout
workflow as a payment demonstration.

A secure server-side payment implementation is required
before using the application for real transactions.

## Project Structure

```text
Fancy_mobile_application/
|
|-- android/
|-- ios/
|-- assets/
|
|-- lib/
|   |-- data/
|   |-- model/
|   |-- notifications/
|   |-- providers/
|   |-- screens/
|   |   |-- admin/
|   |   |-- auth/
|   |   |-- cart/
|   |   |-- favorites/
|   |   |-- home/
|   |   |-- profile/
|   |
|   |-- services/
|   |-- widgets/
|   |-- const.dart
|   |-- firebase_options.dart
|   |-- main.dart
|
|-- firebase.json
|-- pubspec.yaml
|-- pubspec.lock
|-- .gitignore
|-- README.md
```

## Getting Started

### Prerequisites

- Flutter SDK with Dart 3.7 or later
- Android Studio or Visual Studio Code
- Android Emulator or physical Android device
- Firebase project
- FlutterFire CLI
- Stripe test account

### Installation

1. Clone or download the repository.
2. Open the project in your development environment.
3. Install the required Flutter dependencies.

```bash
flutter pub get
```

4. Check your Flutter development environment.

```bash
flutter doctor
```

### Firebase Configuration

1. Create a Firebase project.
2. Register the application with Firebase.
3. Enable Email/Password authentication.
4. Configure Cloud Firestore.
5. Configure Firebase Storage.
6. Configure appropriate Firebase security rules.
7. Generate the Firebase configuration using FlutterFire.

```bash
flutterfire configure
```

### Stripe Configuration

- Use Stripe test credentials during development.
- Configure the publishable key for the mobile application.
- Create PaymentIntents through a secure backend service.
- Never store Stripe secret keys in the mobile application.

The existing payment service requires security
improvements before production use.

### Running the Application

Connect an Android device or start an emulator.

```bash
flutter run
```

## Current Implementation Status

Fancy is an e-commerce mobile application prototype.

Firebase is integrated for user authentication and user
profile management.

Product catalogues, favorites, cart items, reviews and
order history currently use local or sample data.

Order tracking and return requests are demonstration
interfaces rather than fully integrated backend workflows.

Full multi-vendor management, persistent order processing
and production-ready payment verification are planned
improvements.

## Learning Outcomes

This project demonstrates practical experience in:

- Developing mobile applications using Flutter and Dart
- Building reusable and interactive mobile interfaces
- Managing application state with Provider
- Integrating Firebase authentication
- Working with cloud databases and cloud storage
- Implementing e-commerce shopping workflows
- Integrating third-party payment services
- Implementing local notifications
- Organizing mobile applications into modular components
- Applying asynchronous programming concepts

## Future Improvements

- Vendor registration and management
- Individual vendor dashboards
- Product and inventory management
- Cloud-based product catalogue
- Persistent shopping cart and favorites
- Backend-integrated order management
- Real-time order tracking
- Secure server-side Stripe payment processing
- Role-based authorization
- Firebase security rule improvements
- Push notification integration
- Automated unit and widget testing
- CI/CD pipeline integration

## Project Status

E-commerce mobile application prototype developed
using Flutter, Dart, Firebase and Stripe.
