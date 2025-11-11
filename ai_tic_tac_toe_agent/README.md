# 🎮 AI Tic-Tac-Toe Agent Battle

An advanced multi-agent Tic-Tac-Toe game where AI agents powered by different language models compete against each other in real-time. Built with the Agno Agent Framework and Streamlit for an interactive web experience.

## 🚀 Features

### Multi-Model AI Competition
- **Player X**: Configurable AI model (Claude, GPT-4, Gemini, Groq)
- **Player O**: Different AI model for strategic diversity
- **Real-time Competition**: Watch AI agents battle with different reasoning approaches
- **Model Comparison**: Test various LLM capabilities in strategic gameplay

### Advanced Game Engine
- **Strategic AI Behavior**: Each agent analyzes board state and employs tactical thinking
- **Move Validation**: Complete move validation and game state management
- **Win Condition Detection**: Automatic detection of wins, draws, and game completion
- **Coordinate System**: Standard 3x3 grid with (0,0) to (2,2) positioning

### Interactive Visualization
- **Real-time Board Updates**: Live game board with move animations
- **Move History Timeline**: Detailed move tracking with mini-board visualizations
- **Player Status Indicators**: Current player, thinking status, and game state
- **Color-coded Players**: Visual distinction between Player X and Player O moves

### Multi-Agent Architecture
- **Independent Agents**: Each player runs as separate AI agent with distinct personalities
- **Strategic Prompting**: Professional game-playing instructions for optimal performance
- **Turn Management**: Automated turn-based gameplay coordination
- **Error Handling**: Robust move validation and retry logic

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_tic_tac_toe_agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Setup API Keys**
   Create a `.env` file in the project directory:
   ```env
   # Required for OpenAI models (gpt-4o, o3-mini)
   OPENAI_API_KEY=your_actual_openai_api_key_here

   # Optional - for additional models
   ANTHROPIC_API_KEY=your_actual_anthropic_api_key_here  # For Claude models
   GOOGLE_API_KEY=your_actual_google_api_key_here        # For Gemini models
   GROQ_API_KEY=your_actual_groq_api_key_here           # For Groq models
   ```

## 🎯 Usage

1. **Start the application**
   ```bash
   streamlit run app.py
   ```

2. **Configure players**
   - Select AI models for Player X and Player O from the sidebar
   - Choose from available models: GPT-4o, o3-mini, Claude 3.5/3.7, Gemini, Llama

3. **Play the game**
   - Click "▶️ Start Game" to begin the AI battle
   - Watch real-time strategic decision making
   - Use "⏸️ Pause/Resume" to control game flow
   - Click "🔄 New Game" to restart with different model combinations

4. **Monitor progress**
   - View live board updates and move history
   - Track each agent's strategic thinking process
   - Analyze move patterns and game outcomes

## 🤖 Available AI Models

### OpenAI Models
- **gpt-4o**: Advanced reasoning and strategic analysis
- **o3-mini**: Optimized for quick tactical decisions

### Anthropic Models
- **claude-3.5**: Balanced strategic and tactical play
- **claude-3.7**: Enhanced reasoning capabilities
- **claude-3.7-thinking**: Advanced analytical thinking mode

### Google Models
- **gemini-flash**: Fast decision making (gemini-2.0-flash)
- **gemini-pro**: Professional-grade analysis (gemini-2.0-pro-exp-02-05)

### Groq Models
- **llama-3.3**: Open-source strategic gameplay (llama-3.3-70b-versatile)

## 🔄 How It Works

### 1. Agent Initialization
- Two independent Agent instances created with strategic Tic-Tac-Toe prompts
- Each agent receives detailed game rules and winning strategies
- Model-specific configurations for optimal performance

### 2. Game Flow Management
- **Board Analysis**: Each agent analyzes current board state and valid moves
- **Strategic Decision**: AI evaluates winning opportunities and defensive moves
- **Move Execution**: Coordinate-based move submission with validation
- **State Update**: Board state updated with move history and visualization

### 3. Turn-Based Coordination
- Automated turn management between Player X and Player O
- Real-time status updates and thinking indicators
- Move validation with error handling and retry logic
- Game termination detection for wins, draws, and invalid states

### 4. Interactive Visualization
- Live SVG board rendering with move highlighting
- Dual-column move history with mini-board states
- Player-specific color coding and status indicators
- Real-time game state updates and winner announcements

## 📦 Dependencies

### Core Framework
- **agno**: Multi-agent framework (>=2.2.10) for AI agent coordination
- **streamlit**: Interactive web interface framework
- **nest-asyncio**: Asynchronous execution support
- **python-dotenv**: Environment variable management

### AI Model Integrations
- **openai**: GPT models integration
- **anthropic**: Claude models support
- **google-genai**: Gemini models access
- **groq**: Groq/Llama models connectivity

### Utilities
- **rich**: Enhanced logging and console output
- **pillow**: Image processing for board visualization
- **pydantic**: Data validation and settings management

## 🎮 Game Features

### Strategic AI Behaviors
- **Winning Move Detection**: Priority on immediate winning opportunities
- **Defensive Blocking**: Prevention of opponent winning moves
- **Strategic Positioning**: Control of center and corner positions
- **Multi-move Planning**: Advanced lookahead for complex strategies

### Visual Components
- **Live Game Board**: 3x3 grid with real-time move updates
- **Move History**: Chronological timeline with board state snapshots
- **Player Indicators**: Color-coded status for current player and moves
- **Game Controls**: Start, pause, resume, and reset functionality

### Technical Features
- **Move Validation**: Complete coordinate and position validation
- **Error Recovery**: Automatic retry for invalid moves with feedback
- **Game State Management**: Win/draw detection and game termination
- **Model Flexibility**: Easy switching between different AI providers

## ⚙️ Configuration Options

### Game Settings
- **Player Models**: Independent model selection for each player
- **Debug Mode**: Enhanced logging for development and analysis
- **Visual Themes**: Dark mode UI with player-specific color schemes

### Performance Features
- **Real-time Updates**: Live board state synchronization
- **Move History**: Complete game timeline with visual representations
- **Status Indicators**: Current player, thinking status, and game outcome
- **Responsive Design**: Adaptive layout for different screen sizes

## 🔍 Technical Architecture

### Component Structure
```
Main App (app.py)
    ├── Agent Management (agents.py)
    │   ├── Player X Agent
    │   ├── Player O Agent
    │   └── Model Provider Integration
    ├── Game Engine (utils.py)
    │   ├── TicTacToeBoard Class
    │   ├── Move Validation
    │   ├── Win Detection
    │   └── UI Components
    └── Web Interface (Streamlit)
        ├── Model Selection Sidebar
        ├── Game Controls
        ├── Live Board Display
        └── Move History Visualization
```

### Key Components
- **app.py**: Main Streamlit application with game orchestration and UI
- **agents.py**: AI agent creation and model provider management
- **utils.py**: Game engine, board logic, and UI utility functions
- **requirements.txt**: Complete dependency specification for all supported models

## 🚀 Getting Started Example

1. Start the app: `streamlit run app.py`
2. Choose models: Select "claude-3.7-thinking" vs "o3-mini" for an interesting matchup
3. Ensure API keys are configured in your `.env` file
4. Click "▶️ Start Game" and watch the AI battle unfold
5. Observe different strategic approaches between models

The game provides fascinating insights into AI reasoning patterns and strategic thinking across different language models!