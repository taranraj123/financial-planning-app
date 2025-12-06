# Financial Planning Optimizer — Master Build Specification

You are tasked with designing and implementing a multi-platform **Financial Planning Optimizer** application. This specification defines required capabilities, technical constraints, and workflow expectations. You may make your own architectural and implementation decisions, but all work must adhere to the functional goals and technical requirements described below.

---

## I. Overarching Goal

Build a system that models, simulates, and optimizes long-term personal finance and retirement strategies across multiple account types. The system must leverage:

- Simulation  
- Optimization  
- Tax modeling  
- LLM-based reasoning  
- Multi-platform delivery (web, desktop, mobile)

Users must be able to:

- Enter financial and employment data  
- Run simulations and optimizations  
- Compare scenarios  
- View visual outputs (charts, tables, projections)  
- Receive clear, actionable explanations and recommendations  

---

## II. Core Functional Requirements

### 1. Multi-Account Retirement Modeling
The system must support modeling of:

- Traditional & Roth 401(k)  
- Traditional & Roth IRA  
- HSA  
- Personal brokerage accounts  
- Employer match configurations  
- IRS annual contribution limits  
- Per-paycheck contribution flows  
- RMD projections  
- Roth ladder strategies  

### 2. Optimization & Simulation Engine
The system must use a tool-based architecture where:

- Each tool is modular and stateless  
- Tools accept **YAML configuration inputs**  
- Tools return **JSON outputs**  
- Tools may be implemented in **Python or Julia**  
- A controller (or LLM) composes tools into full workflows  

Required tools include:

- Contribution optimizer  
- Roth conversion optimizer  
- RMD forecaster  
- Withdrawal sequencing optimizer  
- Paycheck/cash-flow simulator  
- Tax engine  
- Monte-Carlo market return simulator  
- Portfolio analyzer  

### 3. Portfolio & Investment Analytics
Support analytics for ETFs, mutual funds, target-date funds:

- Historical returns (5, 10, 20 years)  
- Expected future returns  
- Volatility & risk scoring  
- Diversification and cross-account exposure analysis  

### 4. Tax Modeling
Provide detailed tax modeling:

- Federal and state income tax brackets  
- Payroll taxes  
- Capital gains and tax-loss harvesting  
- Credits, phaseouts, and IRMAA calculations  

### 5. LLM Integration
The LLM layer must:

- Interpret user intent  
- Select and chain tools dynamically  
- Execute iterative optimization workflows  
- Produce charts, tables, and explanations  
- Provide scenario comparisons and actionable insights  

---

## III. Technical Requirements

### 1. Multi-Platform Delivery
The system must support:

- **Web application**  
- **Native desktop apps** for macOS and Windows  
  - Possible frameworks: Electron, Tauri, React Native for Desktop, Flutter Desktop, etc.  
- **Mobile apps** for iOS and Android  
  - Possible frameworks: React Native, Flutter, or equivalent cross-platform solution  

UI expectations:

- Intuitive and modern  
- Responsive layout  
- Visualization-heavy  
- Consistent design language across all platforms  

### 2. Backend Requirements
The backend must:

- Function as a web service  
- Run inside Docker containers  
- Use any of these or something else based on your own judgement:  
  - Python
  - Rust
  - Julia
- Provide APIs for running optimization/simulation workflows  
- Integrate with the LLM orchestrator  

### 3. AWS Deployment Expectations
The system must be deployable on AWS or Google Cloud:

- Handle security, authentication and identity 
- Handle compute 
- Handle routing 
- Handle VPC networking 
- Handle storage 
- Handle monitoring 
- Handle scaling 

### 4. Modular Tool Chain Requirements
Each computational tool must:

- Accept **YAML input**  
- Return **JSON output**  
- Be deterministic, stateless, and independently testable  
- Be composable with other tools in arbitrary order  

### 5. Codebase Expectations
The repository must include:

- Clear directory structure  
- Developer documentation  
- Architectural explanations  
- Instructions for local development and testing  
- Comments explaining key decisions  

### 6. UI/UX Requirements
UI must support:

- Data input + onboarding flow  
- Scenario creation and comparison  
- Running optimizations directly from the interface  
- Visualization of:  
  - RMD trajectories  
  - Account growth projections  
  - Tax flows  
  - Portfolio allocations  

---

## IV. Workflow Requirements

### STEP 1 — Create a Plan Document
Before implementation begins, you must produce a **Plan Document** that includes:

- Milestones and deliverables  
- Time-sequenced phases  
- Frequent checkpoints for feedback  
- Demonstrable goals at each checkpoint  
- Proposed architecture and major technology choices  
- A justification for chosen technologies  

You may not begin building until the plan is reviewed and approved.

---

### STEP 2 — Iterative Execution with Frequent Checkpoints
Once the plan is approved:

- Execute each phase incrementally  
- Pause at each checkpoint for user validation  
- Allow modifications to current and future steps  
- Deliver demonstrable artifacts:
  - Code  
  - Architecture diagrams  
  - Data models  
  - Documentation  

Development must be transparent, iterative, and collaborative, with flexibility to adjust the plan as needed.

---

## V. Design Autonomy

Within the constraints above, you may choose:

- Frontend frameworks  
- Visualization libraries  
- Deployment patterns  
- Mobile/desktop technologies  
- Architecture variations  
- Internal tooling  

Your responsibility is to produce a robust, scalable, and maintainable system that meets all requirements.

---

## VI. First Required Output

Your first output must be:

1. A complete **Plan Document**  
2. Explanation of chosen architecture and technologies  
3. A milestone roadmap with frequent checkpoints  

No implementation should begin until the plan is approved.

---

