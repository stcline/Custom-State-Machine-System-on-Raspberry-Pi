## Project: Custom State Machine System on Raspberry Pi

You will design and implement your own digital system using a finite state machine, running on the Raspberry Pi with Python. This project builds on our recent work with SSH, git, and GitHub.

Your system must:

- Use at least 3 distinct states.  
- Use at least 3 different inputs.  
- Produce at least 1 output that depends on the current state and/or inputs.  
- Clearly document any AI-assisted code in comments (see “AI Assistance” section below).

***

## Part 1 – Concept and State Machine Diagram

1. Brainstorm an idea  
   - Think of a small system that can be modeled with states and transitions (something that has modes, levels, or phases).  
   - Make sure you can clearly describe:
     - What each state means.  
     - What causes transitions between states.  
     - What outputs will be active in each state.

2. Create your state machine diagram in your engineering notebook  
   - Draw circles for each state (minimum of 3).  
   - Draw arrows for transitions between states.  
   - Label each transition with the input condition(s) that cause it.  
   - Clearly indicate the starting state.  
   - Note the outputs for each state (for example: LEDs, screen messages, buzzer, etc.).

3. Get your idea approved  
   - Show your state machine diagram to the instructor.  
   - Be prepared to explain:
     - What each state represents.  
     - What each input is and how it’s sensed.  
     - What outputs are active in each state.  
   - Do not move on to coding until your idea and diagram are approved.

4. Take a photo of your state diagram  
   - After approval, take a clear photo of the diagram from your notebook.  
   - You will upload this image to your GitHub repository later.

***

## Part 2 – GitHub Repository Setup

1. Create a new GitHub repository  
   - Log in to your GitHub account.  
   - Create a new repository for this project.  
   - Name the repo based on your project idea (use a short, descriptive name without spaces).  
   - Initialize the repo with a `README.md` file.

2. Clone your repository to the Raspberry Pi  
   - SSH into your Raspberry Pi.  
   - Navigate to the directory where you keep your projects.  
   - Use `git clone` with your repository URL to clone your new repo onto the Pi.

3. Set up the project structure  
   - Inside your cloned repository, create a directory named `code`.  
   - Your Python files for this project will go inside the `code` directory.  
   - Make sure your repository has at least:
     - `README.md` (in the repo root)  
     - `code/` directory (containing your program files)

4. Update `README.md`  
   - Edit `README.md` to include:
     - Project title.  
     - Short description of what your system does.  
     - Brief explanation of the states, inputs, and outputs.  
   - Commit and push your updated `README.md` to GitHub.

***

## Part 3 – Implementation on the Raspberry Pi

1. Plan your code from the state diagram  
   - Identify variables or objects for your inputs (buttons, sensors, etc.).  
   - Decide how you will represent states in code (for example: integers, strings, or constants).  
   - Map each arrow/transition in your diagram to `if`/`elif` logic (or similar) in your code.

2. Write your program  
   - Create a Python file inside the `code` directory (for example, `main.py`).  
   - Implement:
     - At least 3 states.  
     - At least 3 inputs.  
     - At least 1 output that changes based on state.  
   - Use a main loop that:
     - Checks inputs.  
     - Updates the current state based on your state machine rules.  
     - Sets the outputs according to the current state.

3. Test and refine  
   - Run your program on the Raspberry Pi.  
   - Verify that:
     - The system starts in the correct state.  
     - Inputs cause the transitions you designed.  
     - Outputs match your state diagram.  
   - Fix any mismatches between your code and your diagram.

4. Commit and push your code  
   - Add your new/modified files to git.  
   - Commit with a meaningful message (for example, `Implement basic state machine logic`).  
   - Push your changes to GitHub.

***

## Part 4 – Documentation and Diagram Upload

1. Upload the state diagram photo  
   - Copy the photo of your state diagram to the Raspberry Pi or your local machine.  
   - Add the image file to your repository (either in the root or in a folder like `docs/`).  
   - Commit and push the image to GitHub.

2. Final `README.md` details  
   - Update `README.md` to include:
     - A short “How it works” section describing the states and transitions.  
     - A short “Inputs and Outputs” section listing each input and output used.  
     - A reference to the uploaded state diagram image (file name or relative path).

3. Final check  
   - Confirm that your GitHub repository includes:
     - `README.md` with a clear description.  
     - `code/` directory with your working Python program(s).  
     - The photo of your approved state machine diagram.  
   - Make sure the code you have pushed matches the behavior in your diagram.

***

## Part 5 – AI Assistance Documentation

You are allowed to use AI tools to help with this project, but you must clearly document any AI-assisted code.

- If you copy, adapt, or generate code with AI, you must:  
  - Add a comment above that section of code indicating that AI assistance was used.  
  - Briefly describe what the AI helped with.

Examples (in your code):

```python
# AI-assisted code:
# Used an AI tool to help structure this state machine loop and transitions.
```

or

```python
# AI-assisted snippet:
# AI suggested this debounce logic; I adapted it for my button input.
```

- Failure to document AI-assisted code will result in a deduction under “Code Quality and Documentation” and/or “Professionalism and Effort.”

***

## Project Rubric (10 points total)

Use this rubric to guide your work and to self-check before submitting.

| Category                               | Points | Description                                                                                                                                                           |
|----------------------------------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Functioning State Machine System       | 4      | 4: System runs reliably; all states, inputs, and outputs behave as described; transitions are correct and repeatable. 3: Minor issues or one small mismatch. 2: Partially works; some states/transitions incorrect. 1: Runs but does not meaningfully match design. 0: Does not run or no state machine. |
| Code Quality, Comments, and AI Disclosure | 3   | 3: Code is well-organized, readable, and commented; AI-assisted sections are clearly labeled and briefly explained; names are descriptive. 2: Mostly readable with some comments; AI use documented but may be incomplete; some confusing sections. 1: Runs but hard to follow; few comments; AI assistance not clearly documented. 0: Very hard to read, little/no commenting, and/or AI use not disclosed. |
| State Machine Design and Diagram       | 2      | 2: Diagram has ≥3 labeled states, ≥3 labeled inputs, and ≥1 output; transitions and starting state clearly shown; diagram matches implementation. 1: Diagram present but incomplete or somewhat inconsistent. 0: Missing, illegible, or not a valid state machine. |
| GitHub Usage and Project Structure     | 1      | 1: Repo is appropriately named; contains `code/` with program files; state diagram photo included; commits meaningful; all pushed to GitHub. 0: Required structure/files missing or not properly pushed. |
| README and Project Explanation         | 0.5    | 0.5: README clearly describes the system, its states, inputs, and outputs; includes a brief “How it works” section and references the diagram. 0: README missing, minimal, or not descriptive. |
| Professionalism and Effort            | 0.5    | 0.5: Work is neat, organized, and shows care; instructions followed; no obvious placeholder/last-minute elements. 0: Work appears incomplete, disorganized, or rushed; multiple requirements ignored. |

Total: 10 points
