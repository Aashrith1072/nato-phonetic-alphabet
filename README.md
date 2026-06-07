#  NATO Phonetic Alphabet Converter

A Python program that takes any word as input and converts each letter into its NATO Phonetic Alphabet equivalent. Built using Pandas and Dictionary Comprehension.

##  Example
Input:  python

Output: ['Papa', 'Yankee', 'Tango', 'Hotel', 'Oscar', 'November']

##  Features

- Converts any word into NATO phonetic codes instantly
- Case-insensitive input (handles both upper and lowercase)
- Built with Pandas for clean CSV data handling
- Uses Dictionary Comprehension for concise, Pythonic code

##  Tech Stack

- **Python 3.13**
- **Pandas** — CSV reading and DataFrame iteration

## 📁 Project Structure
nato-phonetic-alphabet/
main.py

 nato_phonetic_alphabet.csv 

 README.md


## ⚙️ Setup & Run

1. Clone the repository
```bash
git clone https://github.com/Aashrith1072/nato-phonetic-alphabet.git
cd nato-phonetic-alphabet
```

2. Install dependencies
```bash
uv add pandas
```

3. Run the program
```bash
python main.py
```

##  How to Use

1. Run the program
2. Enter any word when prompted
3. The NATO phonetic equivalent of each letter is printed as a list

##  CSV Format (`nato_phonetic_alphabet.csv`)

| letter | code |
|--------|------|
| A | Alfa |
| B | Bravo |
| C | Charlie |
| D | Delta |
| ... | ... |

##  What I Learned

- Reading and iterating over DataFrames with Pandas using `iterrows()`
- Building dictionaries from CSV data using Dictionary Comprehension
- Combining data lookup with List Comprehension for clean output
- Handling user input and string formatting in Python
