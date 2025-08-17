# Chess Coach – Product Requirements Document (PRD)

## 1. Overview
Chess Coach is a mobile app that allows users to play chess against a computer opponent (Stockfish) while receiving personalized, adaptive coaching from GPT-5. The app is designed to balance learning and enjoyment by providing varying levels of assistance, from full coaching to minimal hints.

## 2. Goals & Objectives
- Help players improve chess skills through real-time coaching.
- Offer an interactive and conversational learning experience powered by GPT-5.
- Allow players to control how much help they want (Full Coaching, Only Hints, No Help).
- Provide strength insights (approximate Elo rating of moves/players).
- Combine Stockfish for accuracy with GPT-5 for explanations and natural coaching.

## 3. Target Audience
- Beginner and intermediate chess players seeking improvement.
- Casual players who want guidance during play.
- Advanced players who want light hints or “coach-style” commentary.

## 4. Features

### 4.1 Gameplay
- Play against Stockfish (adjustable difficulty levels).
- Standard chess rules, legal moves, and game clock options.
- Board displayed in 2D with move highlighting.

### 4.2 Coaching Modes
1. **Full Coaching**: GPT-5 provides proactive hints and evaluations. Explains mistakes, suggests candidate moves. Alerts on blunders. Provides natural hints.
2. **Only Hints**: GPT-5 offers short nudges without full explanations. Encourages discovery.
3. **No Help**: Pure Stockfish game. GPT-5 silent unless user explicitly asks.

### 4.3 User Queries
- Users can ask natural questions: “Why is that move bad?”, “What should I play?”, etc.
- GPT-5 responds with explanations (strategy, tactics, positional ideas).

### 4.4 Player Strength Estimation
- Approximate Elo strength shown for both sides during play.
- Recalculated after every move (Stockfish analysis).
- Visualized as a rating bar.

### 4.5 Game Analysis (Post-game)
- Replay with commentary.
- Blunder/mistake report.
- Suggested improvements.

## 5. Technical Requirements

### 5.1 Core Engines
- **Stockfish**: accurate move generation and evaluation.
- **GPT-5**: natural language coaching.

### 5.2 Data Flow
1. User makes a move → Stockfish updates board.
2. App sends ASCII board state to GPT-5.
3. GPT-5:
   - If user asked a question → provide explanation.
   - If proactive coaching is enabled → provide hint/comment.
   - If a blunder → highlight missed opportunity.
4. App displays Stockfish’s move and coaching output.

### 5.3 Platforms
- iOS and Android (React Native or Flutter).
- Cloud backend for GPT-5 API calls (OpenAI API).

## 6. User Experience (UX)

### 6.1 Game Screen
- Chessboard at center.
- Chat-style panel for coach feedback.
- Coaching toggle button (Full / Hints / None).
- Move list panel with evaluation bar.

### 6.2 Post-game Screen
- “Game Report” with blunders, mistakes, best moves.
- Strength estimation timeline.
- Option to save/share the annotated game.

## 7. Success Metrics
- **Engagement**: average session length, number of games played.
- **Learning**: users reduce blunders over time.
- **Retention**: users return daily/weekly for more games.
- **User Feedback**: high ratings on coaching quality and usability.

## 8. Risks & Considerations
- GPT-5 analysis speed vs. cost (optimize API calls).
- Avoid overwhelming users with text → keep hints short unless explanation requested.
- Ensure Stockfish integration feels seamless.
- Balance between helpful coaching and spoiling the game.
