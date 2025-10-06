# EMI Calculator 💰

A professional Flutter application for calculating Equated Monthly Installments (EMI) for loans with an intuitive and modern user interface.

## Features ✨

- **EMI Calculation**: Calculate monthly EMI based on principal, interest rate, and tenure
- **Comprehensive Results**: Shows EMI, total amount payable, and total interest
- **Professional UI**: Clean, modern design with gradient backgrounds
- **Input Validation**: Handles invalid inputs gracefully
- **Clear Functionality**: Reset all fields with one tap
- **Responsive Design**: Works on different screen sizes
- **Currency Format**: Results displayed in Indian Rupees (₹)

## EMI Formula 📊

The app uses the standard EMI calculation formula:

```
EMI = [P × R × (1+R)^N] / [(1+R)^N - 1]
```

Where:
- **P** = Principal loan amount
- **R** = Monthly interest rate (Annual rate ÷ 12 ÷ 100)
- **N** = Number of monthly installments (Years × 12)

## Calculations 🧮

### Input Parameters
- **Principal Amount**: The loan amount in rupees
- **Interest Rate**: Annual interest rate as percentage
- **Tenure**: Loan duration in years

### Output Results
- **Monthly EMI**: Fixed monthly payment amount
- **Total Amount**: Total amount payable over loan tenure
- **Total Interest**: Total interest paid over loan tenure

## Screens 📱

1. **Main Calculator Screen**: Single screen with input fields and results
2. **Input Section**: Principal amount, interest rate, and tenure fields
3. **Results Section**: EMI calculation results with color-coded values
4. **Action Buttons**: Calculate and Clear functionality

## Getting Started 🚀

### Prerequisites
- Flutter SDK (3.8.1 or higher)
- Dart SDK
- Android Studio / VS Code

### Installation

1. Navigate to the project directory:
   ```bash
   cd emi_calculator
   ```

2. Get dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app:
   ```bash
   flutter run
   ```

## Project Structure 📁

```
lib/
└── main.dart                    # Complete EMI calculator app
```

## UI Features 🎨

### Design Elements
- **Gradient Background**: Blue gradient from dark to light
- **Card Layout**: Elevated cards for input and results sections
- **Material Design 3**: Modern Material Design components
- **Google Fonts**: Roboto font for professional appearance
- **Color Coding**: Different colors for EMI, total amount, and interest

### Input Fields
- **Styled TextFields**: Rounded borders with focus states
- **Icons**: Relevant icons for each input field
- **Number Keyboard**: Numeric input for all fields
- **Labels**: Clear field labels with units

### Results Display
- **Color-coded Values**: 
  - Green for Monthly EMI
  - Orange for Total Amount
  - Red for Total Interest
- **Currency Formatting**: Proper rupee symbol and decimal places
- **Dividers**: Visual separation between result rows

## Use Cases 💼

### Personal Finance
- **Home Loans**: Calculate EMI for home purchases
- **Car Loans**: Determine monthly payments for vehicles
- **Personal Loans**: Plan for personal financing needs
- **Education Loans**: Calculate study loan payments

### Financial Planning
- **Budget Planning**: Understand monthly financial commitments
- **Loan Comparison**: Compare different loan offers
- **Affordability Check**: Determine loan affordability
- **Interest Analysis**: Understand total interest burden

## Example Calculation 📝

**Input:**
- Principal: ₹10,00,000
- Interest Rate: 8.5% per annum
- Tenure: 20 years

**Output:**
- Monthly EMI: ₹8,678.83
- Total Amount: ₹20,82,919.20
- Total Interest: ₹10,82,919.20

## Dependencies 📦

- `google_fonts`: For Roboto typography
- `flutter/material`: Material Design components

## Future Enhancements 🚀

- Add loan amortization schedule
- Include prepayment calculator
- Add different loan types (reducing balance, flat rate)
- Include graphical representation of payments
- Add loan comparison feature
- Include tax benefits calculator
- Add export functionality for results

## Contributing 🤝

Feel free to contribute by:
- Adding new calculation features
- Improving UI/UX design
- Adding more loan types
- Optimizing calculations
- Adding tests

## License 📄

This project is created for educational and practical purposes.