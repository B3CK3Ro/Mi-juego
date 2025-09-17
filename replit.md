# Replit.md

## Overview

This is a Flutter mobile application project in its initial development stage. The project is set up as a cross-platform mobile app that can run on iOS, Android, and web platforms. Currently, it appears to be a starter project with basic Flutter scaffolding and Firebase integration for cloud-based data storage and backend services.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Flutter Framework**: Cross-platform UI toolkit using Dart programming language
- **Material Design**: Uses Material Icons and Cupertino icons for iOS-style components
- **Progressive Web App (PWA)**: Configured with web manifest for installable web experience
- **Responsive Design**: Supports multiple screen sizes and orientations with portrait-primary preference

### Mobile Platform Support
- **Multi-platform Deployment**: Configured for iOS, Android, and web deployment
- **Native Features**: Web app capabilities including offline support and home screen installation
- **Icon Management**: Multiple icon sizes (192px, 512px) with maskable variants for different platforms

### Backend Architecture
- **Firebase Integration**: Uses Cloud Firestore as the primary database solution
- **NoSQL Database**: Document-based storage with real-time synchronization capabilities
- **Cross-platform SDK**: Firebase Flutter SDK provides unified API across all platforms

### Build System
- **Flutter Build Tools**: Standard Flutter compilation and asset management
- **Asset Pipeline**: Automatic font and icon bundling with manifest generation
- **Web Optimization**: Flutter web renderer with bootstrap loading system

## External Dependencies

### Firebase Services
- **Cloud Firestore**: NoSQL document database for real-time data storage and synchronization
- **Firebase Platform Interface**: Abstraction layer for Firebase services across platforms
- **Firebase Web SDK**: Web-specific Firebase implementation

### Flutter Ecosystem
- **Cupertino Icons**: iOS-style iconography package
- **Material Icons**: Google Material Design icon set
- **Flutter Web**: Web platform support for browser deployment

### Development Tools
- **Dart SDK**: Programming language runtime and development tools
- **Flutter SDK**: Framework libraries and build tools
- **Pub Package Manager**: Dependency management system for Dart/Flutter packages