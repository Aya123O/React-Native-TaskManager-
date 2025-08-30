# TaskMaster - Simple Task Manager App

TaskMaster is a clean, intuitive React Native task management application built with TypeScript. It allows users to add, complete, and delete tasks with a focus on code quality and user experience.

## Features

- **Add Tasks**: Quickly add new tasks with a simple input field
- **Mark as Complete**: Toggle task completion status with visual feedback
- **Delete Tasks**: Remove tasks you no longer need
- **Clean UI**: Modern, intuitive interface with visual feedback
- **Type Safety**: Full TypeScript implementation for better code quality
- **Accessibility**: Comprehensive accessibility support
- **Responsive Design**: Works on both iOS and Android devices

## Technical Highlights

- **TypeScript**: Full type safety with well-defined interfaces
- **Custom Hooks**: Clean separation of logic with `useTaskManager`
- **Component Architecture**: Modular, reusable components
- **Design System**: Consistent spacing, colors, and typography
- **Code Quality**: Comprehensive comments and documentation
- **Accessibility**: Full support for screen readers and accessibility tools

## Setup Instructions

### Prerequisites

- Node.js (v14 or newer)
- Expo CLI (`npm install -g expo-cli`)

### Installation

1. Clone or download this repository
2. Navigate to the project directory: `cd TaskMaster`
3. Install dependencies: `npm install`
4. Start the development server: `expo start`

### Running the App

After starting the development server:
- Press `a` to open the app on an Android emulator
- Press `i` to open the app on an iOS simulator
- Scan the QR code with the Expo Go app on your physical device

### Type Checking and Linting

```bash
# Run TypeScript compiler to check for errors
npm run type-check

# Note: Add ESLint for additional code quality checks