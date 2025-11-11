# 🔍 AI Domain Deep Research Agent

An advanced AI research system built with the Agno Agent Framework, Together AI's Qwen model, and Composio tools integration. This intelligent agent conducts comprehensive domain research by generating targeted questions, performing multi-source searches, and compiling professional McKinsey-style reports with Google Docs integration.

## 🚀 Features

### Intelligent Research Workflow
- **Automated Question Generation**: AI generates 5 specific yes/no research questions tailored to your domain
- **Multi-Source Research**: Combines Tavily Search, Perplexity AI, and web sources for comprehensive coverage
- **Professional Report Compilation**: Creates structured, analytical reports in McKinsey consulting style
- **Google Docs Integration**: Automatically creates and saves reports to Google Drive

### Advanced AI Capabilities
- **Together AI Qwen 235B Model**: Leverages state-of-the-art language model for deep analysis
- **Composio Tool Integration**: Seamless access to search engines and productivity tools
- **Agno Agent Framework**: Robust multi-agent orchestration and task management
- **Structured Output Processing**: Extracts clean, formatted content from AI reasoning

### Professional Research Features
- **Domain-Specific Analysis**: Tailors research approach based on specified field (politics, economics, technology, etc.)
- **Executive Summary Generation**: Creates concise overviews with key findings
- **Analytical Narrative Style**: Avoids Q&A format for polished, flowing analysis
- **Source Integration**: Combines findings from multiple authoritative sources

### Interactive User Experience
- **Streamlit Web Interface**: Clean, intuitive UI with real-time progress tracking
- **Expandable Result Sections**: Organized display of questions, research, and final reports
- **Progress Visualization**: Step-by-step workflow with progress indicators
- **Session State Management**: Maintains research progress across interactions

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_domain_deep_research_agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Composio tools**
   ```bash
   composio add googledocs
   composio add perplexityai
   ```

4. **Setup API Keys**
   Create a `.env` file or configure in the app sidebar:
   ```env
   TOGETHER_API_KEY=your_together_ai_api_key
   COMPOSIO_API_KEY=your_composio_api_key
   ```

## 🎯 Usage

1. **Start the application**
   ```bash
   streamlit run ai_domain_deep_research_agent.py
   ```

2. **Configure credentials**
   - Enter Together AI API key (get from https://together.ai)
   - Enter Composio API key (get from https://composio.ai)

3. **Define research scope**
   - Input your research topic (e.g., "American Tariffs")
   - Specify the domain (e.g., "Politics", "Economics", "Technology")

4. **Execute research workflow**
   - Click "Generate Research Questions" to create targeted questions
   - Review the AI-generated questions for your topic
   - Click "Start Research" to begin comprehensive analysis
   - Monitor progress as each question is researched

5. **Generate final report**
   - Click "Compile Final Report" to create professional analysis
   - View the completed report with executive summary, analysis, and conclusions
   - Access the automatically created Google Doc for sharing and collaboration

## 🔄 How It Works

### 1. Question Generation Phase
- **Topic Analysis**: AI analyzes the research topic and domain context
- **Question Formulation**: Generates 5 specific yes/no questions for focused research
- **Domain Tailoring**: Questions customized for the specified field of study
- **Output Parsing**: Extracts clean question list from AI reasoning content

### 2. Multi-Source Research Phase
- **Tavily Search Integration**: Comprehensive web search for current information
- **Perplexity AI Analysis**: Deep analytical search for expert insights
- **Source Combination**: Merges findings from multiple authoritative sources
- **Progress Tracking**: Real-time updates as each question is researched

### 3. Report Compilation Phase
- **McKinsey-Style Structuring**: Professional consulting report format
- **Executive Summary**: Concise overview of key findings and implications
- **Analytical Sections**: Detailed analysis for each research area
- **Conclusion Synthesis**: Overall insights and implications
- **Google Docs Creation**: Automated document creation and formatting

### 4. Interactive Presentation
- **Streamlit Interface**: Clean, professional web application
- **Expandable Sections**: Organized display of results and reports
- **Session Management**: Maintains state across user interactions
- **Real-time Updates**: Live progress indicators and status updates

## 📦 Dependencies

### Core Framework
- **agno**: Multi-agent framework (>=2.2.10) for AI agent orchestration
- **streamlit**: Interactive web application framework
- **python-dotenv**: Environment variable management

### AI & Tools Integration
- **together**: Together AI API client for Qwen model access
- **composio**: Tool integration platform for external services
- **composio-agno**: Agno framework integration for Composio tools

### Composio Tools
- **Tavily Search**: Web search engine integration
- **Perplexity AI**: Advanced AI search and analysis
- **Google Docs**: Document creation and management

## 🎮 Example Use Cases

### Academic Research
- **Literature Reviews**: Comprehensive analysis of academic topics across disciplines
- **Policy Analysis**: Research policy implications and historical context
- **Technology Assessment**: Evaluation of emerging technologies and impacts
- **Market Studies**: Analysis of market trends and competitive landscapes

### Business Intelligence
- **Competitive Analysis**: Research competitors and industry developments
- **Market Entry Studies**: Analysis of new market opportunities
- **Regulatory Research**: Understanding compliance and regulatory changes
- **Technology Due Diligence**: Assessment of technology investments

### Consulting Projects
- **Client Research**: Comprehensive background analysis for consulting engagements
- **Industry Analysis**: Deep dives into specific industry sectors
- **Strategic Planning**: Research to support strategic decision-making
- **Risk Assessment**: Analysis of potential risks and opportunities

## ⚙️ Configuration Options

### Research Parameters
- **Topic Definition**: Flexible topic input with domain specification
- **Question Count**: Fixed 5-question format for focused analysis
- **Research Depth**: Multi-source integration for comprehensive coverage
- **Report Style**: McKinsey consulting format for professional output

### Technical Settings
- **AI Model**: Together AI Qwen 235B for advanced reasoning
- **Search Tools**: Configurable integration with Tavily and Perplexity
- **Document Format**: HTML-formatted Google Docs output
- **Progress Tracking**: Real-time status updates and indicators

## 🔍 Technical Architecture

### Component Structure
```
Main App (ai_domain_deep_research_agent.py)
    ├── Question Generator Agent
    │   ├── Topic Analysis
    │   ├── Domain Context
    │   └── Question Formulation
    ├── Research Task Agent
    │   ├── Tavily Search Integration
    │   ├── Perplexity AI Analysis
    │   └── Multi-source Synthesis
    └── Report Compiler Agent
        ├── McKinsey-style Structure
        ├── Executive Summary
        ├── Analytical Sections
        └── Google Docs Creation
```

### Key Components
- **ai_domain_deep_research_agent.py**: Main application with Streamlit interface and agent orchestration
- **requirements.txt**: Python dependencies for AI models and tool integrations
- **Agno Framework**: Multi-agent coordination and task management
- **Together AI Integration**: Advanced language model for research and analysis
- **Composio Tools**: External service integration for search and document creation

## 🚀 Getting Started Example

1. Start the app: `streamlit run ai_domain_deep_research_agent.py`
2. Enter API keys: Configure Together AI and Composio credentials
3. Define research: Topic "Renewable Energy Adoption" in domain "Technology"
4. Generate questions: AI creates 5 targeted research questions
5. Execute research: Multi-source analysis provides comprehensive findings
6. Compile report: Professional McKinsey-style document created in Google Docs

This system transforms complex research tasks into structured, actionable insights with professional-grade documentation!