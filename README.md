# Calorie Calculator

An Android application developed for the Mobile Applications course.

The application helps users calculate their estimated daily calorie needs, track their weight goals, save previous calculations, and search for food products.

## 1. Project Idea

The goal of this project is to create a simple and easy-to-use calorie calculator for Android devices.

Users can enter their personal information, select their physical activity level, choose a weight goal, and calculate their estimated daily calorie requirements.

## 2. Features

- Calculate daily calorie needs using the Mifflin–St Jeor formula.
- Select gender, age, height, and weight.
- Estimate physical activity using daily steps and weekly workouts.
- Choose between three goals:
  - Lose weight.
  - Maintain weight.
  - Gain weight.
- Save previous calculations.
- View, edit, and delete calculation history.
- Search for food products using the Open Food Facts API.
- Calculate calories based on food quantity in grams.
- Support for light and dark themes.

## 3. How It Works

1. Open the application.
2. Enter gender, age, height, and weight.
3. Select a physical activity level or estimate it using steps and workouts.
4. Choose a weight goal.
5. Press the calculate button.
6. View the estimated daily calorie requirements.
7. Open the history screen to review, edit, or delete saved calculations.
8. Use the food search screen to find products and calculate calories for a specific quantity.

The application uses the Mifflin–St Jeor formula and adjusts the result according to physical activity and the selected goal.

All calorie values are estimates intended for general informational purposes.

## 4. Architecture

The application is written in Kotlin and follows the MVVM architecture with the Repository pattern.

Main components:

- **Activities** – handle the user interface and navigation.
- **ViewModel** – manages UI-related data and operations.
- **Repository** – separates data operations from the UI.
- **Room Database** – stores calculation history locally.
- **DAO** – provides database access operations.
- **CalorieCalculator** – contains the calorie calculation formulas.
- **ActivityLevelCalculator** – estimates physical activity levels.
- **CalculationInputValidator** – validates user input.
- **FoodProductLogic** – handles food matching and calorie calculations.
- **FoodSearchService** – handles food search requests.

## 5. Technologies Used

- Kotlin
- Android Studio
- Android SDK
- XML layouts
- Material Components
- AndroidX
- Room Database
- KSP
- ViewModel
- Repository pattern
- RecyclerView
- REST API
- Open Food Facts
- JUnit 4
- Espresso
- Spotless
- ktlint
- Detekt
- LeakCanary

## 6. Requirements

- Minimum Android version: Android 7.0 (API 24).
- Compile SDK: 37.
- Target SDK: 37.
- No user account or registration is required.

## 7. Screenshots

Screenshots of the application are available in the repository:

[View application screenshots](screenshots/)

The screenshots demonstrate the main screen, calculation result, calculation history, and food search functionality.

## 8. Tests and Code Quality

The project includes 38 local JUnit tests covering:

- Calorie calculations and activity multipliers.
- Validation of age, height, weight, steps, and workouts.
- Food-name translation and product matching.
- Calorie calculations for different food quantities.
- Updating saved calculations after a weight change.
- Repository operations such as adding, updating, and deleting records.

The project also includes one Espresso UI test that checks whether the food-search screen opens correctly.

### Unit Test Coverage

The latest locally generated unit-test coverage report showed:

- Instructions coverage: 24%.
- Lines coverage: 24%.
- Branches coverage: 64%.

### Code Quality

The project uses:

- Spotless with ktlint for Kotlin code formatting.
- Detekt for static code analysis.
- LeakCanary in debug builds to help detect memory leaks.

All configured formatting and static analysis checks passed during the final local verification.

### Running the Tests

From the project root, use:

- Unit tests: `.\gradlew.bat :app:testDebugUnitTest`
- Espresso tests: `.\gradlew.bat :app:connectedDebugAndroidTest`
- Code quality checks: `.\gradlew.bat :app:spotlessCheck :app:detekt`

To generate the unit-test coverage report, run:

`.\gradlew.bat :app:createDebugUnitTestCoverageReport`

The HTML report is generated in:

`app/build/reports/coverage/test/debug/index.html`

## 9. How to Run the Project

1. Clone or download this repository.
2. Open the project in Android Studio.
3. Wait for Gradle Sync to finish.
4. Start an Android emulator or connect an Android device.
5. Select the app configuration.
6. Press Run.

## 10. Release APK

The signed release APK is included in the repository.

[Download the Calorie Calculator APK](apk/app-release.apk)

## 11. Repository

[GitHub – MobileApps2026-2401321031](https://github.com/Sheniz31/MobileApps2026-2401321031)

## 12. Author

Mobile Applications course project.
