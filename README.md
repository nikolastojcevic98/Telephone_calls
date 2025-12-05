# 📞 Phone Call Simulation System (Python)

## 📌 Project Description
This project simulates a **phone call system** using text files as data sources for people, phone numbers, blocked numbers and call records.  
It includes features such as call history tracking, blocked contacts, directory search, and call simulation.  
The system combines **Python logic** with data structures (Graph, Trie) and algorithms (Quick Sort) to provide efficient functionality.

---

## ⚙️ Features
- **Text file data sources**: people, phone numbers, and call records.  
- **Blocked contacts**: prevents calls to specific people.  
- **Call simulation**: emulate phone calls between users with duration tracking.  
- **Call history**: maintain records of calls and their lengths.  
- **Directory search**: search by first name, last name, or phone number.  
- **Sorting**: Quick Sort algorithm allows sorting the directory by user preference.  
- **Graph structure**: represents who has talked to whom.  
- **Trie structure**: optimizes fast search in the phone directory.  

---

## 📂 Project Structure
```
phone-calls/
├── data/
│   ├── blocked.txt        # list of blocked people
│   ├── phones.txt       # phone numbers
│   └── calls.txt         # call records
├── python/
│   ├── telephone_exchange.py   # class with basic information functionalities
│   ├── methods.py         # helper methods which are often used
│   ├── graph1.py             # graph implementation for call connections
│   ├── qsort.py             # quick sort algorithm imlementation
│   ├── trie.py              # trie implementation for fast search
│   └── main.py              # main entry point
└── README.md
```

---

## 🚀 How to Run
1. Prepare text files in the `data/` folder (`blocked.txt`, `phones.txt`, `calls.txt`).  
2. Install Python dependencies (standard library only, no external packages required).  
3. Run the main script:  
   ```bash
   python main.py
   ```  
4. Use the menu to simulate calls, search the directory, and view call history.

---

## 🎯 Goal
The project demonstrates how to build a **phone call simulation system** with:  
- realistic call history and blocking logic,  
- efficient search and sorting using **Trie** and **Quick Sort**,  
- relationship mapping between users via **Graph**.  

It serves as a practical example of combining algorithms, data structures, and Python scripting for a real-world inspired application.  