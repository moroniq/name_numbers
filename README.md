Number to Words Converter 🔢🗣️

This Python script converts numerical values (from 0 up to 1,000,000) into their equivalent English words.



📌 How it works

The user provides an integer number (e.g., 190200).



The program breaks down the number using:



Floor division (//) to identify hundreds, thousands, and millions.



Modulo operator (%) to handle remainders.



The script maps these values to words using custom dictionaries (small\_dict and medium\_dict).



The program displays the full English word representation of the number.



💬 Example interaction



Enter a number to convert: 190200

one hundred ninety thousand two hundred



Enter a number to convert: 15

fifteen

🛠 Technologies used

Python 3



Dictionaries for mapping digits to words



Nested if/elif/else structures for complex linguistic logic



Math operators (//, %) for numerical decomposition



F-strings for clean text output



🧠 What this project demonstrates

Complex logic handling: Managing "teen" numbers vs. standard tens.



Hierarchical conditions: Carefully nested branching to handle hundreds and thousands correctly.



Data structures: Efficient use of dictionaries as lookup tables.



Algorithm design: Converting abstract math into natural language syntax.



Created with 💡 by Olga Kęska

