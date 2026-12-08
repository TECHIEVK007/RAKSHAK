# Rakshak
Protecting users from fake investment apps.

## How it works
APK / message / screenshot → convert APK → run checks → LLM finds evidence → risk score → result page

## Project structure
Backend/
  main.py          → starts the app and receives uploads
  decompiler.py    → converts the APK into readable code
  analyzers.py     → runs the checks (Play Store, token, UPI, text)
  llm_analyzer.py  → the LLM reads the code and explains the result
  scoring.py       → gives the risk score
  rules.json       → keywords and weights
Frontend/          → the page users see
Samples/           → test files for the demo

## Who does what
Vamsi     → llm_analyzer.py, scoring.py, rules.json, main.py
Sarandeep → decompiler.py, analyzers.py
Tejaswi   → Frontend/
