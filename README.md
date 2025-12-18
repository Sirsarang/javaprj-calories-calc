# 🍎 Calorie Calculator – Java Console Application

A simple and modular **Java-based Calorie Calculator** that calculates **Basal Metabolic Rate (BMR)** and **daily calorie requirements** based on user input such as gender, age, weight, height, and activity level.

This project is suitable for **college submissions**, **Java fundamentals practice**, and **resume-ready mini projects**.

---

## 📌 Features

* Calculates **BMR (Basal Metabolic Rate)**
* Calculates **daily calorie needs** based on activity level
* Uses **modular OOP design**
* Console-based user interaction
* Clean and beginner-friendly code structure

---

## 🛠️ Technologies Used

* **Java (JDK 17+)**
* Command Line / Terminal
* Object-Oriented Programming (OOP)

---

## 📂 Project Structure

```
javaprj calories calc/
│
├── MainApp.java              # Application entry point
├── UserInputHandler.java     # Handles user input
├── CalorieCalculator.java    # Business logic for calorie calculation
├── ResultDisplay.java        # Displays output
├── UserData.java             # Data model class
```

---

## ▶️ How to Run the Project

### 1️⃣ Navigate to the project directory

```bash
cd ~/Desktop/javaprj\ calories\ calc
```

### 2️⃣ Compile all Java files

```bash
javac *.java
```

### 3️⃣ Run the application

```bash
java MainApp
```

---

## 🧪 Sample Input / Output

**Input:**

```
Enter your gender (M/F): M
Enter your age (in years): 32
Enter your weight (in kilograms): 85
Enter your height (in centimeters): 165
Enter your activity level (sedentary/moderate/active): moderate
```

**Output:**

```
Your Basal Metabolic Rate (BMR) is: 1837 calories per day.
Your estimated daily calorie needs are: 2848 calories per day.
```

---

## 🧠 BMR Formula Used

### For Men:

```
BMR = 10 × weight (kg) + 6.25 × height (cm) − 5 × age + 5
```

### For Women:

```
BMR = 10 × weight (kg) + 6.25 × height (cm) − 5 × age − 161
```

### Activity Multipliers

| Activity Level | Multiplier |
| -------------- | ---------- |
| Sedentary      | 1.2        |
| Moderate       | 1.55       |
| Active         | 1.9        |

---

## 🚀 Future Enhancements

* BMI calculation
* Goal-based calorie recommendations (weight loss / gain)
* Input validation & error handling
* Convert to **Spring Boot REST API**
* Add unit tests

---

## 📄 License

This project is created for **educational purposes**.

---

## 👤 Author

**Sarang Anupam**
B.Tech Final Year Student | Java Developer Aspirant

---

⭐ *If you like this project, feel free to enhance or convert it into a Spring Boot application!*
