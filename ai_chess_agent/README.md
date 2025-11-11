# ♜ AI Chess Agent: Autonomous Chess Battle

An advanced AI vs AI chess game system where two AutoGen agents play strategic chess against each other in a real-time Streamlit interface. Features complete move validation, game state management, and visual board representation.

## 🚀 Features

### Multi-Agent Chess Architecture
- **Agent White**: GPT-4o-mini powered strategic chess player controlling white pieces
- **Agent Black**: GPT-4o-mini powered tactical chess player controlling black pieces
- **Game Master**: Non-LLM proxy agent for move validation and game state management

### Advanced Chess Engine
- Complete chess ruleset implementation using python-chess library
- Real-time move validation and illegal move prevention
- Automatic checkmate, stalemate, and insufficient material detection
- UCI (Universal Chess Interface) move notation support
- Legal move generation and verification

### Interactive Visualization
- SVG-based chess board rendering with move highlighting
- Real-time board state updates after each move
- Complete move history visualization with agent attribution
- Move arrows and square highlighting for clarity
- Responsive board sizing for different screen sizes

### Strategic AI Gameplay
- AI-powered position evaluation and tactical analysis
- Dynamic strategy adaptation based on board state
- Professional chess player system prompts for realistic gameplay
- Configurable game length (1-1000 moves)
- Turn-based conversation management between agents

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_chess_agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get OpenAI API Key**
   - Sign up for an [OpenAI account](https://platform.openai.com/)
   - Obtain your API key for GPT-4o-mini access

## 🎯 Usage

1. **Start the application**
   ```bash
   streamlit run ai_chess_agent.py
   ```

2. **Configure the game**
   - Enter your OpenAI API key in the sidebar
   - Set the maximum number of moves (recommended: 5-10 for demo, 200+ for full games)

3. **Play the game**
   - Click "Start Game" to begin the AI vs AI chess battle
   - Watch real-time move analysis and board updates
   - View complete move history with visual representations

4. **Game management**
   - Use "Reset Game" to start a new match
   - Monitor game state for checkmate, stalemate, or draws
   - View detailed move descriptions and piece movements

## 🔄 How It Works

### 1. Agent Initialization
- Two ConversableAgent instances are created with professional chess player prompts
- Game Master proxy agent handles move validation without LLM calls
- Function registration for move execution and legal move queries

### 2. Game Flow Management
- **Move Planning**: Each agent calls `available_moves()` to get legal options
- **Move Execution**: Agents call `execute_move(move)` with UCI notation
- **Validation**: Game Master validates moves against chess.Board legal moves
- **State Update**: Board state updated with move history and visualization

### 3. Turn-Based Conversation
- Nested chat system manages alternating turns between agents
- Each agent analyzes the current position before making moves
- Game Master acts as termination condition checker for proper turn flow
- Summary generation with reflection for game analysis

### 4. Real-Time Visualization
- SVG board generation with move arrows and highlighting
- Move history storage with agent attribution
- Visual feedback for game state changes (check, checkmate, stalemate)
- Responsive UI updates after each move

## 📦 Dependencies

- **streamlit**: Web interface framework
- **chess**: Complete chess engine and move validation (v1.11.1)
- **autogen**: Multi-agent conversation framework (v0.6.1)
- **cairosvg**: SVG rendering and conversion
- **pillow**: Image processing and display

## 🎮 Game Features

### Chess Engine Capabilities
- Full chess ruleset implementation (castling, en passant, promotion)
- Checkmate and stalemate detection
- Insufficient material draws
- Move validation and error handling
- UCI move notation parsing

### AI Agent Behaviors
- Strategic position analysis
- Tactical pattern recognition
- Opening principles and endgame knowledge
- Dynamic strategy adaptation
- Professional chess terminology usage

### Visualization Components
- Real-time SVG board rendering
- Move history timeline
- Piece movement arrows
- Square highlighting for last moves
- Game status indicators

## ⚙️ Configuration Options

### Game Settings
- **Max Turns**: Configurable from 1-1000 moves
- **API Model**: Uses GPT-4o-mini for optimal speed/cost balance
- **Board Size**: Adjustable SVG rendering (300px default, 400px for moves)
- **Move Format**: UCI notation (e.g., "e2e4", "Ng1f3")

### Performance Notes
- Demo games (5-10 moves): ~1-2 minutes, minimal API costs
- Short games (20-30 moves): ~5-10 minutes, moderate API usage
- Full games (200+ moves): ~30-60 minutes, significant API consumption

## 🔍 Technical Architecture

### Agent System
```
Agent White ←→ Game Master ←→ Agent Black
     ↓              ↓              ↓
Available_moves() Execute_move() Available_moves()
     ↓              ↓              ↓
  GPT-4o-mini   Chess Engine   GPT-4o-mini
```

### Key Components
- **ai_chess_agent.py**: Main application with Streamlit interface and agent orchestration
- **requirements.txt**: Python dependencies for chess engine and AI framework
- **AutoGen integration**: Multi-agent conversation management and function registration
- **Python-chess library**: Complete chess engine with move validation and board representation

## 🚀 Getting Started Example

1. Start the app: `streamlit run ai_chess_agent.py`
2. Enter your OpenAI API key in the sidebar
3. Set max turns to 5 for a quick demo
4. Click "Start Game" and watch the AI agents battle
5. Observe the move-by-move board progression and agent reasoning

The game provides a fascinating glimpse into AI strategic thinking and chess gameplay patterns!