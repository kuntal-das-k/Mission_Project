# Math Question Paper Generator 📝

A sleek, modern web application for dynamically generating mathematics question papers for Class 11 and 12, based on the West Bengal Council of Higher Secondary Education (WBCHSE) syllabus. The project features a clean, glassmorphic UI built with Tailwind CSS.

**[https://effortlesspapergenerator.vercel.app]** 👈 



---

## ✨ Features

This version has been rebuilt with a focus on performance, modern design, and usability.

* **Dual Database System:** Uses separate CSV files for **MCQs** and **Subjective Questions** for better organization and management.
* **Advanced Filtering:** Filter questions by **Class**, **Difficulty Level**, and select **multiple Chapters** at once.
* **Structured Paper Generation:** Easily define the number of questions required for each section (MCQs, 2 Marks, 4 Marks, and 5 Marks).
* **Stunning Glassmorphic UI:** Built with **Tailwind CSS**, the interface is clean, responsive, and features a cool 3D tilt effect on the control panel.
* **Print-Friendly Output:** A dedicated print button formats the generated paper perfectly, removing all unnecessary UI elements for a clean printout.
* **Warning System:** If not enough questions are available to meet the criteria, the system displays a clear warning without failing.
* **Fully Responsive:** The layout seamlessly adapts to desktops, tablets, and mobile devices.

---

## 🛠️ Technologies Used

The project is built with a focus on modern, efficient frontend technologies, requiring no backend.

* **Frontend:** HTML5, JavaScript (ES6)
* **Styling:** **Tailwind CSS**
* **Fonts:** Google Fonts (Inter & Hind Siliguri)

---

## 📂 Project Structure

The project has a simple and clean file structure:

```
├── index.html            # The main landing page
├── generator.html        # The question generator application
├── Math_Database.csv     # Database for 2, 4, and 5 mark questions
└── MCQ_Database.csv      # Database for 1 mark multiple-choice questions
```

---

## 💡 How It Works

1.  **Data Loading:** On page load, the application asynchronously fetches both `Math_Database.csv` and `MCQ_Database.csv`.
2.  **Custom CSV Parsing:** A lightweight, built-in JavaScript function parses the text from the CSV files into structured arrays of question objects.
3.  **Dynamic Filtering:** The chapter list is dynamically populated based on the selected class. The question pools are filtered in real-time based on the user's selections (class, difficulty, chapters).
4.  **Paper Generation:** When the "Generate Paper" button is clicked:
    * It retrieves the required number of questions for each mark section.
    * It randomly selects questions from the filtered pools.
    * It constructs the final HTML for the paper, including a header, distinct sections, and proper formatting for MCQs and their options.
5.  **Printing:** The "Print" button uses the browser's native print functionality (`window.print()`). Special CSS rules (`@media print`) are applied to ensure only the question paper is printed, with a clean, professional layout.

---

## 🙏 Acknowledgements

This project was created as a heartfelt gift for a teacher, aiming to provide a useful and modern tool for creating educational materials.
