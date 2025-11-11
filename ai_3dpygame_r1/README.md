# 🎮 AI 3D PyGame Visualizer with DeepSeek R1

An advanced AI-powered PyGame code generator that combines DeepSeek R1's reasoning capabilities with OpenAI's code extraction and automated browser visualization on Trinket.io.

## 🚀 Features

- **Natural Language to PyGame**: Generate complex PyGame visualizations from natural language descriptions
- **DeepSeek R1 Reasoning**: Advanced reasoning model for understanding and planning PyGame implementations
- **Code Extraction**: Clean, executable code extraction using OpenAI GPT-4o
- **Automated Visualization**: Browser automation agents that automatically run code on Trinket.io
- **Streamlit Interface**: User-friendly web interface for seamless interaction
- **Multi-Agent System**: Specialized agents for navigation, coding, execution, and viewing

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_3dpygame_r1
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get API Keys**
   - [DeepSeek API Key](https://platform.deepseek.com/) - For reasoning and code generation
   - [OpenAI API Key](https://platform.openai.com/) - For code extraction and browser automation

## 🎯 Usage

1. **Start the application**
   ```bash
   streamlit run ai_3dpygame_r1.py
   ```

2. **Configure API Keys**
   - Enter your DeepSeek and OpenAI API keys in the sidebar

3. **Generate PyGame Code**
   - Enter a natural language description of your desired PyGame visualization
   - Click "Generate Code" to see the reasoning and extracted code

4. **Visualize Automatically**
   - Click "Generate Visualization" to automatically run the code on Trinket.io
   - The system will open a browser, navigate to Trinket, paste the code, and execute it

## 🔄 How It Works

### 1. Query Processing
User enters a natural language description (e.g., "Create a particle system simulation where 100 particles emit from the mouse position and respond to keyboard-controlled wind forces")

### 2. AI Reasoning & Code Generation
- **DeepSeek R1**: Analyzes the query and provides detailed reasoning with PyGame implementation
- **OpenAI GPT-4o**: Extracts clean, executable Python code from the reasoning

### 3. Automated Visualization
Multi-agent browser automation system:
- **Navigator Agent**: Opens and navigates to Trinket.io PyGame editor
- **Coder Agent**: Waits for user input and manages code insertion
- **Executor Agent**: Runs the code by clicking the execute button
- **Viewer Agent**: Monitors the running visualization

### 4. Interactive Interface
Streamlit provides an intuitive interface for:
- API key configuration
- Query input with examples
- Real-time reasoning display
- Code generation and viewing
- Automated visualization triggering

## 📦 Dependencies

- **agno**: Multi-agent framework (>=2.2.10)
- **langchain-openai**: OpenAI integration for LangChain
- **browser-use**: Browser automation for web interactions
- **streamlit**: Web interface framework

## 🎮 Example Queries

- "Create a bouncing ball simulation with gravity"
- "Generate a snake game with colorful segments"
- "Make a particle system with mouse interaction"
- "Create a simple platformer with jumping physics"
- "Design a space invaders-style game"

## 🤖 Multi-Agent Architecture

The system uses specialized agents for different tasks:

1. **Reasoning Agent** (DeepSeek R1): Understands requirements and plans implementation
2. **Code Extraction Agent** (OpenAI): Cleans and formats the generated code
3. **Navigation Agent**: Handles web browser navigation
4. **Coding Agent**: Manages code input and editing
5. **Execution Agent**: Triggers code execution
6. **Viewing Agent**: Monitors the running visualization

## 🔧 Technical Stack

- **Frontend**: Streamlit for web interface
- **AI Models**: DeepSeek R1 for reasoning, OpenAI GPT-4o for code extraction
- **Automation**: Browser-use for web automation
- **Multi-Agent**: Agno framework for agent orchestration
- **Visualization**: Trinket.io PyGame environment

## 🚀 Getting Started Example

1. Start the app: `streamlit run ai_3dpygame_r1.py`
2. Enter API keys in the sidebar
3. Try this query: "Create a particle system simulation where 100 particles emit from the mouse position"
4. Click "Generate Code" to see the reasoning and code
5. Click "Generate Visualization" to automatically run it on Trinket.io

## 🔍 Key Components

- **ai_3dpygame_r1.py**: Main application file with Streamlit interface and agent orchestration
- **requirements.txt**: Python dependencies for the project
- **Multi-agent workflow**: Automated browser interaction for seamless code visualization