# Chess Coach – Functional Specification Document (FSD)

## 1. User Stories
- **As a beginner**, I want explanations of mistakes so I can learn from them.  
- **As an intermediate player**, I want hints without spoilers so I can discover tactics.  
- **As an advanced player**, I want accurate opponent moves with minimal commentary.  

## 2. Functional Requirements
- Play standard chess against Stockfish.  
- Allow mode selection (Full Coaching, Hints, None).  
- Provide natural-language responses to queries.  
- Highlight blunders and tactical opportunities.  
- Show approximate Elo estimation per move.  
- Post-game analysis with blunder reports.  

## 3. Non-Functional Requirements
- Fast response (<2s for hints).  
- Mobile-first design (iOS/Android).  
- Scalable backend for GPT-5 calls.  

## 4. User Flows
### 4.1 Starting a Game
1. User selects coaching mode.  
2. Game begins vs Stockfish.  

### 4.2 During Game
- User makes move → feedback shown (if enabled).  
- User may type a question → GPT-5 answers.  

### 4.3 After Game
- Report screen shows blunders, strengths, Elo graph.  
