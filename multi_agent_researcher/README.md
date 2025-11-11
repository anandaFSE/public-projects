# 📰 Multi-Agent HackerNews Researcher

An intelligent research system powered by the Agno Agent Framework that leverages a team of specialized AI assistants to research HackerNews stories and users. Built with GPT-4o-mini agents that collaborate to gather, analyze, and synthesize information from HackerNews, web sources, and article content for comprehensive research reports.

## 🚀 Features

### Multi-Agent Research Team
- **HackerNews Researcher**: Specialized agent for extracting top stories and user data from HackerNews API
- **Web Searcher**: DuckDuckGo-powered agent for comprehensive web research and additional context
- **Article Reader**: Newspaper4k-enabled agent for extracting detailed content from article URLs
- **Team Coordination**: Orchestrated workflow with structured research methodology

### Comprehensive Research Capabilities
- **HackerNews Story Analysis**: Access to trending stories, discussion threads, and user profiles
- **Deep Content Extraction**: Full article text analysis from linked sources
- **Web Context Research**: Additional information gathering from search engines
- **Synthesized Reporting**: Thoughtful summaries with titles, analysis, and reference links

### Advanced Content Processing
- **Agno Framework Integration**: Robust multi-agent coordination and task management
- **GPT-4o-mini Intelligence**: Cost-effective, high-performance language model for all agents
- **Structured Workflow**: Sequential agent collaboration with defined roles and responsibilities
- **Real-time Processing**: Live research execution with progress tracking

### Interactive Research Interface
- **Streamlit Web Application**: Clean, intuitive interface for research queries
- **Real-time Results**: Live display of research progress and findings
- **Markdown Formatting**: Professional presentation of research outputs
- **Debug Mode**: Transparent view of agent interactions and decision-making

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd multi_agent_researcher
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get OpenAI API Key**
   - Sign up for an [OpenAI account](https://platform.openai.com/)
   - Obtain your API key for GPT-4o-mini access

4. **Run the application**
   ```bash
   streamlit run research_agent.py
   ```

## 🎯 Usage

### Getting Started
1. **Launch the application** using the command above
2. **Enter your OpenAI API key** in the provided password field
3. **Input your research query** in the text field
4. **Watch the multi-agent team** collaborate to gather and analyze information
5. **Review the comprehensive research report** with findings and references

### Research Query Examples
- **Technology Trends**: "Latest developments in AI and machine learning"
- **Startup Analysis**: "Recent Y Combinator company launches and funding"
- **Industry News**: "Cybersecurity incidents and data breaches in 2024"
- **Open Source Projects**: "Popular new GitHub repositories and developer tools"
- **Market Analysis**: "Tech IPOs and acquisition announcements"

### Research Workflow
The system follows a structured research methodology:
1. **HackerNews Search**: Find relevant stories and discussions on your topic
2. **Content Extraction**: Read full articles from story URLs for detailed information
3. **Web Research**: Search for additional context and background information
4. **Synthesis**: Compile findings into a thoughtful, engaging summary with references

## 🔄 How It Works

### 1. Agent Initialization
- **HackerNews Researcher**: Configured with HackerNews API tools for story and user data access
- **Web Searcher**: Equipped with DuckDuckGo search tools and datetime context
- **Article Reader**: Set up with Newspaper4k tools for web content extraction
- **Team Formation**: All agents coordinated under HackerNews Team with shared objectives

### 2. Research Execution Workflow
```
Research Query → HackerNews Search → Article Reading → Web Search → Final Synthesis
       ↓                 ↓                ↓             ↓            ↓
   User Input → Story Discovery → Content Analysis → Context Gathering → Report Generation
```

### 3. Agent Collaboration Process
- **Sequential Coordination**: Agents work in a structured sequence for optimal results
- **Information Sharing**: Each agent builds upon previous findings
- **Quality Assurance**: Multiple perspectives ensure comprehensive coverage
- **Synthesis Integration**: Final agent combines all findings into coherent narrative

### 4. Output Generation
- **Structured Reports**: Title, executive summary, detailed analysis, and reference links
- **Markdown Formatting**: Professional presentation suitable for sharing and documentation
- **Source Attribution**: Clear references to original HackerNews posts and external sources
- **Actionable Insights**: Key takeaways and implications highlighted

## 📦 Dependencies

### Core Framework
- **agno**: Multi-agent framework (>=2.2.10) for agent coordination and team management
- **streamlit**: Web application framework for interactive user interface

### AI Model Integration
- **openai**: OpenAI API client for GPT-4o-mini model access

### Research Tools
- **HackerNewsTools**: Built-in Agno tool for HackerNews API integration
- **DuckDuckGoTools**: Web search capabilities for additional research
- **Newspaper4kTools**: Article extraction and content analysis

## 🎮 Research Use Cases

### Technology Research
- **Emerging Technologies**: Research cutting-edge developments in AI, blockchain, IoT
- **Developer Tools**: Analysis of new programming languages, frameworks, and tools
- **Startup Ecosystem**: Investigation of new companies, funding rounds, and market trends
- **Open Source Projects**: Evaluation of popular repositories and community developments

### Industry Analysis
- **Market Trends**: Research on technology market movements and predictions
- **Company News**: Analysis of major tech company announcements and strategies
- **Product Launches**: Investigation of new product releases and their reception
- **Security Incidents**: Research on cybersecurity events and their implications

### Academic & Educational
- **Research Paper Discussions**: Analysis of academic papers discussed on HackerNews
- **Educational Resources**: Discovery of learning materials and courses
- **Conference Coverage**: Research on tech conferences and their key announcements
- **Best Practices**: Investigation of industry best practices and methodologies

## ⚙️ Technical Specifications

### Agent Configuration
- **Model**: GPT-4o-mini for optimal cost-performance balance
- **Team Structure**: Hierarchical coordination with clear role definitions
- **Debug Mode**: Enabled for transparency in agent decision-making
- **Response Display**: Shows individual agent contributions for full visibility

### Research Parameters
- **Story Sources**: HackerNews top stories, new stories, and user submissions
- **Content Depth**: Full article text extraction with metadata analysis
- **Search Scope**: Web-wide search for additional context and verification
- **Output Format**: Structured markdown with clear sections and references

### Performance Features
- **Real-time Processing**: Live execution with immediate result display
- **Scalable Architecture**: Handles complex research queries efficiently
- **Error Handling**: Robust error management for reliable operation
- **Resource Optimization**: Efficient API usage and processing

## 🔍 Technical Architecture

### Multi-Agent System
```
HackerNews Team (GPT-4o-mini)
    ├── HackerNews Researcher
    │   ├── Story Discovery
    │   ├── User Analysis
    │   └── Discussion Threading
    ├── Article Reader
    │   ├── URL Processing
    │   ├── Content Extraction
    │   └── Metadata Analysis
    └── Web Searcher
        ├── DuckDuckGo Search
        ├── Context Research
        └── Fact Verification
```

### Data Flow
```
User Query → Team Orchestration → Agent Execution → Result Synthesis → Output Display
     ↓              ↓                    ↓              ↓                ↓
Query Input → Role Assignment → Parallel Processing → Data Integration → Markdown Report
```

### Key Components
- **research_agent.py**: Main Streamlit application with multi-agent orchestration
- **requirements.txt**: Minimal dependency specification for lightweight deployment
- **Agno Framework**: Multi-agent coordination with built-in tools integration
- **OpenAI Integration**: GPT-4o-mini model for intelligent analysis and synthesis

## 🚀 Getting Started Example

1. Start the app: `streamlit run research_agent.py`
2. Enter your OpenAI API key in the password field
3. Try this query: "Recent developments in large language models and AI safety"
4. Watch the team work:
   - HackerNews Researcher finds relevant stories
   - Article Reader extracts full content from links
   - Web Searcher gathers additional context
   - Team synthesizes comprehensive report
5. Review the final research summary with actionable insights and references

This system transforms complex research tasks into structured, comprehensive analyses by leveraging the collective intelligence of specialized AI agents!