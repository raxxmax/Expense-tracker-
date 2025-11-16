# Expense Tracker Android

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![API](https://img.shields.io/badge/API-21%2B-brightgreen.svg?style=flat)](https://android-arsenal.com/api?level=21)
[![Platform](https://img.shields.io/badge/platform-Android-green.svg)](https://www.android.com)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)](https://github.com/yourusername/ExpenseTrackerAndroid)
[![Kotlin](https://img.shields.io/badge/kotlin-1.9.0-blueviolet.svg?logo=kotlin)](https://kotlinlang.org)

A production-ready Android expense tracking application built with modern architecture patterns and best practices. Expense Tracker helps users efficiently manage their daily expenses with intuitive UI, comprehensive analytics, and seamless data synchronization.

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Usage Guide](#usage-guide)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [Testing](#testing)
- [Performance](#performance)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Changelog](#changelog)
- [License](#license)
- [Support](#support)

## 🎯 Overview

Expense Tracker is a feature-rich expense management application designed to provide users with complete visibility into their spending patterns. Built with modern Android development practices, the app delivers a seamless user experience with offline-first architecture and real-time data synchronization.

**Key Metrics:**
- Lightweight footprint (<20MB)
- Minimal battery impact
- Offline-first functionality
- Support for 50,000+ transactions

## ✨ Key Features

### Core Functionality
- **Expense Management**: Add, edit, delete, and categorize expenses with rich metadata
- **Multi-Category Support**: Pre-defined and custom expense categories with color coding
- **Date Filtering**: View expenses by date range with flexible filtering options
- **Smart Search**: Full-text search across expense descriptions and notes

### Analytics & Insights
- **Visual Analytics**: Interactive pie charts and bar graphs for spending analysis
- **Category Breakdown**: Detailed spending distribution by category
- **Trend Analysis**: Month-over-month and year-over-year spending trends
- **Budget Tracking**: Set and monitor spending budgets by category
- **Export Data**: Generate reports in CSV format for external analysis

### User Experience
- **Offline-First**: Full functionality available without internet connection
- **Real-time Sync**: Automatic synchronization across devices (requires backend service)
- **Dark Mode**: Full dark mode support for comfortable viewing
- **Accessibility**: Compliant with WCAG 2.1 AA standards

### Advanced Features
- **Recurring Expenses**: Automate recurring transaction creation
- **Multi-currency Support**: Track expenses in multiple currencies
- **Receipt Attachments**: Capture and store receipt images
- **Data Backup**: Automatic local and cloud backup options

## 🏗️ Architecture

### Design Pattern: MVVM + Clean Architecture

```
┌─────────────────────────────────────────────┐
│            Presentation Layer               │
│  (Composables, ViewModels, Navigation)      │
└─────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────┐
│           Domain Layer (Optional)           │
│  (Use Cases, Repository Interfaces)         │
└─────────────────────────────────────────────┘
                      ↓
┌─────────────────────────────────────────────┐
│             Data Layer                      │
│  (Room DAO, Network, SharedPreferences)     │
└─────────────────────────────────────────────┘
```

### Component Interactions

**Presentation Layer:**
- Jetpack Compose UI components
- ViewModels for state management
- Navigation Compose for screen navigation

**Domain Layer:**
- Use cases for business logic
- Repository interfaces for abstraction

**Data Layer:**
- Room Database for local persistence
- DAOs for database operations
- Repositories for data access orchestration

**Dependency Injection:**
- Dagger Hilt for automated dependency injection
- Custom Qualifiers for multiple implementations
- Scope management (Singleton, Activity, Fragment)

## 🛠️ Tech Stack

| Component | Technology | Version |
|-----------|-----------|---------|
| **Language** | Kotlin | 1.9.0+ |
| **UI Framework** | Jetpack Compose | 1.5.0+ |
| **Architecture** | MVVM + Clean Architecture | - |
| **DI Container** | Dagger Hilt | 2.47 |
| **Local Database** | Room | 2.5.1 |
| **Async Handling** | Coroutines | 1.7.0 |
| **State Management** | StateFlow/ViewModel | - |
| **Testing** | JUnit4, Mockito | 4.1.0 |
| **Charts** | MPAndroidChart | 3.1.0 |
| **HTTP Client** | Retrofit + OkHttp | 2.9.0, 4.10.0 |
| **Navigation** | Navigation Compose | 2.6.0 |
| **Build System** | Gradle | 7.4+ |
| **Min API** | Android 5.0 (API 21) | - |
| **Target API** | Android 14 (API 34) | - |

## 📋 Prerequisites

- **Android Studio**: Bumblebee (2021.1.1) or later
  - Download: https://developer.android.com/studio
- **Java Development Kit**: JDK 11 or later
  - Verify: `java -version`
- **Android SDK**:
  - Minimum SDK: API 21 (Android 5.0)
  - Target SDK: API 34 (Android 14)
  - Build Tools: 34.0.0 or later
- **Gradle**: 7.4 or later (included with Android Studio)
- **Git**: 2.25.0 or later for repository cloning

## 📦 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/ExpenseTrackerAndroid.git
cd ExpenseTrackerAndroid
```

### Open in Android Studio

1. Launch Android Studio
2. Click **File** → **Open**
3. Navigate to the cloned project directory
4. Select the root folder and click **OK**

### Configure Project

```bash
# Sync Gradle files
./gradlew clean

# Build the project
./gradlew build

# Run unit tests
./gradlew test

# Run instrumented tests
./gradlew connectedAndroidTest
```

### Run on Device/Emulator

```bash
# Install and run on connected device
./gradlew installDebug
./gradlew runDebug

# Alternative: Use Android Studio's Run button
# Select emulator or physical device from the device selector dropdown
```

### Building Release APK

```bash
# Generate signed release APK
./gradlew bundleRelease

# Output location: app/build/outputs/bundle/release/app-release.aab
```

## 📖 Usage Guide

### Adding an Expense

1. **Navigate to Add Expense Screen**
   - Tap the floating action button (FAB) on the home screen
   - Or select "Add Expense" from the menu

2. **Enter Expense Details**
   - **Amount**: Enter the expense amount in your default currency
   - **Category**: Select from predefined categories or create a custom one
   - **Description**: Add a brief description for reference
   - **Date**: Select the date of the expense (defaults to today)
   - **Tags** (Optional): Add tags for advanced filtering
   - **Receipt** (Optional): Attach a photo or document

3. **Save the Expense**
   - Review all details carefully
   - Tap "Save" to add to your records
   - Confirmation toast appears upon success

### Viewing & Managing Expenses

**View All Expenses:**
- Home screen displays recent expenses
- Tap "View All" to access complete expense list
- Sort by date (newest first, oldest first)
- Filter by date range and category

**Edit an Expense:**
- Long press on any expense item
- Select "Edit" from context menu
- Modify details as needed
- Save changes

**Delete an Expense:**
- Swipe left on an expense item
- Confirm deletion when prompted
- Action can be undone within 5 seconds

**Search Expenses:**
- Use search bar to find expenses by:
  - Amount
  - Description
  - Category
  - Date

### Tracking with Analytics

**Access Stats Dashboard:**
1. Navigate to "Analytics" tab from bottom navigation
2. Select time period: This Week, This Month, This Year, Custom

**View Insights:**
- **Pie Chart**: Spending distribution by category
- **Bar Chart**: Daily spending trends
- **Summary Cards**: Total spent, average expense, highest category
- **Category Details**: Click on chart segments for detailed breakdown

**Generate Reports:**
1. Tap "Export" button
2. Select format (CSV, PDF)
3. Choose date range and categories
4. Generate and share report

### Budget Management

1. Navigate to **Settings** → **Budgets**
2. Create new budget:
   - Select category
   - Set monthly limit
   - Enable notifications
3. Monitor progress from dashboard
4. Receive alerts when approaching limit

## 🔌 API Documentation

### Room Database Entities

#### Expense Entity
```kotlin
@Entity(tableName = "expenses")
data class Expense(
    @PrimaryKey(autoGenerate = true)
    val id: Int = 0,
    val amount: Double,
    val category: String,
    val description: String,
    val date: Long, // Timestamp in milliseconds
    val currency: String = "USD",
    val notes: String? = null,
    @ColumnInfo(name = "created_at")
    val createdAt: Long = System.currentTimeMillis()
)
```

#### Category Entity
```kotlin
@Entity(tableName = "categories")
data class Category(
    @PrimaryKey
    val id: String,
    val name: String,
    val colorHex: String,
    val icon: String,
    val isCustom: Boolean = false
)
```

### Key Repository Methods

```kotlin
// Get all expenses with pagination
suspend fun getAllExpenses(page: Int, pageSize: Int): List<Expense>

// Get expenses by date range
suspend fun getExpensesByDateRange(startDate: Long, endDate: Long): List<Expense>

// Get expenses by category
suspend fun getExpensesByCategory(category: String): List<Expense>

// Add new expense
suspend fun addExpense(expense: Expense): Long

// Update expense
suspend fun updateExpense(expense: Expense)

// Delete expense
suspend fun deleteExpense(id: Int)

// Get category statistics
suspend fun getCategoryStats(startDate: Long, endDate: Long): List<CategoryStat>
```

### ViewModel State Management

```kotlin
data class ExpenseUiState(
    val expenses: List<Expense> = emptyList(),
    val isLoading: Boolean = false,
    val errorMessage: String? = null,
    val selectedDateRange: DateRange? = null,
    val selectedCategory: String? = null
)
```

## 💾 Database Schema

### Tables

**expenses**
```
- id (INTEGER, PRIMARY KEY)
- amount (REAL, NOT NULL)
- category (TEXT, NOT NULL)
- description (TEXT)
- date (INTEGER, NOT NULL)
- currency (TEXT, DEFAULT 'USD')
- notes (TEXT)
- created_at (INTEGER)
- updated_at (INTEGER)
```

**categories**
```
- id (TEXT, PRIMARY KEY)
- name (TEXT, NOT NULL)
- colorHex (TEXT)
- icon (TEXT)
- isCustom (INTEGER, DEFAULT 0)
```

**budgets**
```
- id (INTEGER, PRIMARY KEY)
- category (TEXT, NOT NULL)
- limit (REAL, NOT NULL)
- month (INTEGER)
- year (INTEGER)
- notificationEnabled (INTEGER, DEFAULT 1)
```

### Database Migrations

Database migrations are handled automatically using Room's migration framework:

```kotlin
private val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(database: SupportSQLiteDatabase) {
        database.execSQL("ALTER TABLE expenses ADD COLUMN currency TEXT DEFAULT 'USD'")
    }
}
```

## 🧪 Testing

### Unit Tests

Run unit tests with:
```bash
./gradlew test
```

Test coverage includes:
- Repository logic
- ViewModel state management
- Use case business logic
- Utility functions

**Example Unit Test:**
```kotlin
@get:Rule
val instantExecutorRule = InstantTaskExecutorRule()

@Test
fun testAddExpenseUpdatesStateFlow() = runTest {
    val expense = Expense(amount = 50.0, category = "Food", description = "Lunch")
    viewModel.addExpense(expense)
    
    advanceUntilIdle()
    
    assertEquals(1, viewModel.uiState.value.expenses.size)
}
```

### Instrumented Tests

Run instrumented tests with:
```bash
./gradlew connectedAndroidTest
```

Tests include:
- Database operations (Room DAO tests)
- UI interactions (Compose tests)
- Navigation flows

**Example Instrumented Test:**
```kotlin
@get:Rule
val composeTestRule = createComposeRule()

@Test
fun testAddExpenseButton() {
    composeTestRule.setContent {
        ExpenseTrackerApp()
    }
    
    composeTestRule.onNodeWithText("Add Expense").performClick()
    composeTestRule.onNodeWithText("Amount").assertIsDisplayed()
}
```

### Test Coverage

Generate coverage report:
```bash
./gradlew testDebugUnitTestCoverage
```

Current coverage targets:
- **Overall**: >80%
- **Repositories**: >90%
- **ViewModels**: >85%

## ⚡ Performance

### Optimization Strategies

1. **Database Optimization**
   - Indexed queries on frequently accessed columns
   - Pagination for large datasets
   - Lazy loading of images

2. **UI Performance**
   - Composition stability with Compose
   - Remember blocks for expensive calculations
   - LazyColumn for large expense lists

3. **Memory Management**
   - Proper ViewModel scope management
   - Immediate release of unused resources
   - Image caching with Coil

### Performance Metrics

- **App Launch Time**: <2 seconds
- **Expense List Load**: <500ms (100 items)
- **Analytics Rendering**: <1 second
- **Memory Usage**: <100MB (normal usage)

### Monitoring

Integrate Crashlytics for production monitoring:
```kotlin
// Automatic crash reporting enabled in release builds
// Custom events for performance tracking
FirebaseAnalytics.getInstance(context).logEvent("expense_added", bundleOf())
```

## 🔐 Security

### Data Protection

1. **Local Storage**
   - All sensitive data encrypted using EncryptedSharedPreferences
   - Database encryption with SQLCipher (optional)

2. **Network Communication**
   - TLS 1.2+ for all API calls
   - Certificate pinning for critical endpoints
   - Request/response signing

3. **Authentication**
   - Biometric authentication support
   - Secure token storage
   - Automatic session timeout (15 minutes)

### Implementation Example

```kotlin
// Encrypted SharedPreferences
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val encryptedSharedPreferences = EncryptedSharedPreferences.create(
    context,
    "secret_shared_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)
```

### Best Practices

- ✅ Never log sensitive data
- ✅ Validate all user inputs
- ✅ Use ProGuard/R8 for code obfuscation
- ✅ Keep dependencies updated
- ✅ Regular security audits

## 🔧 Troubleshooting

### Common Issues

**Issue: Gradle Sync Fails**
```
Solution:
1. File → Invalidate Caches → Invalidate and Restart
2. Delete .gradle folder in project root
3. Run: ./gradlew clean build
```

**Issue: App Crashes on Launch**
```
Solution:
1. Check logcat for error messages:
   ./gradlew installDebug
   adb logcat -s ExpenseTracker
2. Verify minimum SDK is API 21+
3. Check AndroidManifest permissions
```

**Issue: Database Migration Error**
```
Solution:
1. Uninstall app completely
2. Clear app data from Settings
3. Rebuild and reinstall
4. Check migration version numbers
```

**Issue: Slow Performance**
```
Solution:
1. Check for N+1 queries in database operations
2. Enable Compose Layout Inspector
3. Monitor memory usage in Profiler
4. Reduce animation complexity in debug builds
```

### Debug Logging

Enable debug logs in BuildConfig:
```kotlin
if (BuildConfig.DEBUG) {
    Timber.plant(Timber.DebugTree())
}
```

Access device logs:
```bash
adb logcat -s ExpenseTracker:V
```

## 🤝 Contributing

We welcome contributions from the community! Please follow these guidelines:

### Code Standards

- **Language**: Kotlin (100%)
- **Formatting**: ktlint + Android Studio formatter
- **Testing**: Minimum 80% code coverage for new features
- **Documentation**: Comprehensive KDoc comments

### Contribution Process

1. **Fork the Repository**
   ```bash
   git clone https://github.com/yourusername/ExpenseTrackerAndroid.git
   ```

2. **Create Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Follow Code Style**
   ```bash
   ./gradlew ktlintFormat
   ```

4. **Write Tests**
   - Unit tests for business logic
   - Instrumented tests for UI changes
   - Maintain >80% coverage

5. **Commit with Descriptive Messages**
   ```bash
   git commit -m "feat: add expense filtering by date range"
   ```

6. **Push and Create Pull Request**
   ```bash
   git push origin feature/your-feature-name
   ```

### Pull Request Template

```
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change

## Testing
Describe test coverage added

## Screenshots
Attach screenshots if UI changes

## Checklist
- [ ] Code follows style guidelines
- [ ] Tests added and passing
- [ ] Documentation updated
```

### Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code.

## 📝 Changelog

### [2.0.0] - 2024-01-15

**Added**
- Multi-currency support
- Budget tracking feature
- Receipt attachment functionality
- Advanced filtering and search
- Export to CSV/PDF

**Improved**
- Performance optimization for large datasets
- UI/UX improvements in analytics dashboard
- Enhanced security with biometric authentication

**Fixed**
- Date range filtering edge cases
- Category deletion cascade issues

### [1.5.0] - 2023-12-20

**Added**
- Dark mode support
- Expense recurring setup
- Category customization

**Improved**
- Navigation flow refinement

### [1.0.0] - 2023-11-01

**Initial Release**
- Basic expense tracking
- Category management
- Analytics dashboard
- Offline-first functionality

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2024 [Your Name/Organization]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

## 💬 Support

### Get Help

- **Documentation**: [docs/](docs/) folder in repository
- **Issues**: [GitHub Issues](https://github.com/yourusername/ExpenseTrackerAndroid/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/ExpenseTrackerAndroid/discussions)
- **Email**: support@expensetracker.app

### Report Bugs

1. Check if issue already exists
2. Provide clear title and description
3. Include:
   - Steps to reproduce
   - Expected vs actual behavior
   - Android version and device model
   - App version
   - Logcat output

**Bug Report Template:**
```
**Android Version:** [e.g., 13]
**Device:** [e.g., Pixel 6]
**App Version:** [e.g., 2.0.0]

**Describe the bug:**
[Clear description]

**Steps to reproduce:**
1. 
2.

**Expected behavior:**
[What should happen]

**Actual behavior:**
[What actually happens]

**Logs:**
[Relevant logcat output]
```

## 🔗 Related Resources

- [Android Developers Documentation](https://developer.android.com/)
- [Jetpack Compose Guide](https://developer.android.com/jetpack/compose)
- [Room Persistence Library](https://developer.android.com/training/data-storage/room)
- [Dagger Hilt Setup](https://developer.android.com/training/dependency-injection/hilt-android)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)

## 👥 Authors

- **[Rahul sharma]** - *Initial work* - [raxxmax](https://github.com/raxxmax)



**If you found this project helpful, please consider starring ⭐ the repository!**
