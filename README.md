<div align="center">
<h2>🤖 AI Game Judge: RPS-Plus</h2>
<h3>Applied AI Engineer - Conversational Agent Assignment</h3>
<p>A state-aware, prompt-driven AI Referee that evaluates user moves using Natural Language Understanding and Gemini 2.5 Flash.</p>
</div>

---

## 📋 Project Overview
**RPS-Plus Judge** is an intelligent referee system built for the **upliance.ai** assignment. It moves away from traditional hardcoded logic (regex/if-else) and uses **Agentic Prompting** to manage a "Rock-Paper-Scissors-Plus" game. 

The system understands human intent, enforces strict constraints (like the One-Time-Bomb rule), and provides structured, explainable decisions.

### 🎯 Key Design Principles
✅ **Prompt-Driven Logic**: The "rules of the game" live in the instructions, not the code. The AI is the sole decision-maker.<br>
✅ **Separation of Concerns**: 
- **Intent**: LLM interprets synonyms (e.g., "heavy stone" → rock).
- **State**: Python maintains the "Scoreboard" and "Bomb Usage" history.
- **Judge**: The Referee persona evaluates the round result.<br>
✅ **Zero-Logic Code**: Python acts only as the "Glue," injecting state and displaying the final Pandas DataFrame.

---

## ✨ Core Features
✔️ **Dynamic Constraint Enforcement** – Real-time tracking of the "Once-per-game" bomb rule via state-injection.<br>
✔️ **Semantic Intent Understanding** – Correctly identifies moves even when wrapped in natural language sentences.<br>
✔️ **Structured Output Schema** – Strict JSON formatting ensures 100% reliable handshakes between AI and Code.<br>
✔️ **Explainable AI (XAI)** – A detailed `reasoning` field explains every decision (e.g., why a move was marked UNCLEAR).<br>
✔️ **Turn-Waste Logic** – Correctly handles invalid or ambiguous moves by wasting the turn without progressing the round.

---

## 🏗️ Architecture & Flow


1. **User Input**: Free-form text (e.g., "I'll use my explosive bomb!").
2. **State Injection**: Python sends the current round number and `bomb_used` status to the LLM.
3. **Reasoning**: The LLM evaluates the move against the rules and state.
4. **Structured Decision**: The AI returns a JSON object with intent, judgment, and reasoning.
5. **Scoreboard**: Python updates the match history and displays a final Pandas summary.

---

## 🚀 Installation & Setup

### **Prerequisites**
- Python 3.8+
- Google Gemini API Key (from Google AI Studio)

### **Local Setup**
1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Neelanjan2448040/upliance-assignment.git](https://github.com/Neelanjan2448040/upliance-assignment.git)
   cd upliance-assignment
   ```

2. **Install dependencies:**
   ```bash
   pip install google-generativeai python-dotenv pandas
   ```

3. **Configure Environment**:
       Create a .env file in the root directory and add:
          GEMINI_API_KEY = your_actual_api_key_here

5. **Run the Application:**
   * **Option A: Standard Jupyter Interface**
     ```bash
     jupyter notebook Assignment.ipynb
     ```
     *Then, click **"Run All"** or execute cells manually.*
     
   * **Option B: Headless Execution (Command Line)**
     ```bash
     jupyter nbconvert --to notebook --execute --inplace Assignment.ipynb
     ```
