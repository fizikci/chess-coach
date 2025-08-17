# Chess Coach – Technical Specification Document (TSD)

## 1. Architecture Overview
- **Frontend**: React Native / Flutter (cross-platform mobile).  
- **Backend**: Node.js/Express API server.  
- **Engines**:  
  - Stockfish (embedded or server-hosted).  
  - GPT-5 (via OpenAI API).  
- **Database**: PostgreSQL (game history, users).  

## 2. Data Flow
1. User makes move on frontend.  
2. Move sent to backend → Stockfish updates position.  
3. Position sent to GPT-5 → generates coaching feedback.  
4. Backend returns Stockfish move + GPT-5 commentary.  

## 3. APIs
- **/move**: submit player move, get Stockfish reply.  
- **/hint**: request hint from GPT-5.  
- **/analysis**: request game report post-match.  

## 4. Security & Performance
- Secure API keys (env vars).  
- Optimize GPT calls by batching board state + questions.  
- Local caching of Stockfish evaluations.  

## 5. Deployment
- Cloud hosting (AWS or GCP).  
- CI/CD pipeline.  
- Monitoring with logs + alerts.  
