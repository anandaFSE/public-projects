# AI Agent Systems

A collection of multi-agent systems demonstrating practical applications of autonomous agent architectures in domains including game theory, financial analysis, research automation, and data processing.

## Projects

### Game Theory & Strategic Systems
- **[AI Chess Agent](ai_chess_agent/)** - Multi-agent chess system with GPT-4 powered players, complete move validation, and real-time visualization
- **[AI 3D Game Engine](ai_3dpygame_r1/)** - 3D game framework with AI-driven mechanics
- **[AI Tic Tac Toe](ai_tic_tac_toe_agent/)** - Game theory implementation with strategic agent behavior analysis

### Financial Analysis
- **[AI Financial Coach](ai_financial_coach_agent/)** - Multi-agent financial advisory system with budget optimization, debt analysis, and investment strategies using Google ADK

### Research & Data Analysis
- **[Multi-Agent Researcher](multi_agent_researcher/)** - Collaborative research framework with specialized agent roles for comprehensive analysis
- **[Domain Research Agent](ai_domain_deep_research_agent/)** - Deep domain analysis with structured research methodologies
- **[AQI Analysis Agent](ai_aqi_analysis_agent/)** - Environmental data processing with predictive modeling capabilities

### Business Process Automation
- **[Email GTM Agent](ai_email_gtm_outreach_agent/)** - Go-to-market automation with personalized outreach generation

## Architecture

### Multi-Agent Frameworks
- **AutoGen**: Conversational AI framework for agent coordination
- **Google ADK**: Agent Development Kit for structured multi-agent workflows
- **Custom Implementations**: Domain-specific agent architectures

### Core Technologies
- **LLM Integration**: GPT-4, GPT-4o-mini, Google Gemini
- **Visualization**: Plotly, SVG rendering, Streamlit interfaces
- **Data Processing**: Pandas, NumPy, real-time analytics
- **Game Engines**: Python-chess, PyGame, custom game frameworks

## Installation

Each project contains isolated dependencies:

```bash
cd <project_directory>
pip install -r requirements.txt
```

API keys required for:
- OpenAI (GPT models)
- Google AI (Gemini models)

Configuration details in individual project READMEs.

## Implementation Notes

### Agent Communication Patterns
- Conversational turn-taking with termination conditions
- Function calling for tool integration
- State management across agent interactions
- Structured output schemas with Pydantic validation

### Performance Considerations
- Asynchronous processing where applicable
- Streaming responses for real-time interaction
- Memory-efficient data structures
- Configurable model parameters for cost/performance optimization

## Usage

Projects are designed as standalone implementations demonstrating specific agent patterns. Each includes comprehensive documentation of the agent architecture, communication protocols, and integration patterns.

## Technical Details

See individual project directories for:
- Architecture diagrams
- API documentation
- Performance benchmarks
- Extension guidelines