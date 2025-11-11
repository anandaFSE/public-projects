# 📧 AI Email GTM Outreach Agent

An advanced end-to-end multi-agent system that automates B2B outreach using GPT-5 and Exa search. This intelligent application discovers relevant companies, finds the right contacts, researches personalization insights, and drafts tailored emails in your preferred style - all through a sophisticated multi-agent workflow.

## 🚀 Features

### Multi-Agent Workflow Architecture
- **Company Finder Agent**: Uses Exa web search to discover companies matching your targeting criteria and offering
- **Contact Finder Agent**: Identifies 2-3 relevant decision makers per company with contact information
- **Research Agent**: Gathers 2-4 interesting insights per company from websites and Reddit for genuine personalization
- **Email Writer Agent**: Leverages GPT-5 to produce concise, structured outreach emails in your preferred style

### Target Contact Prioritization
- **Founder's Office**: CEOs, Co-founders, and C-suite executives
- **GTM/Sales Leadership**: VPs of Sales, Chief Revenue Officers, Sales Directors
- **Partnerships/BD**: Business Development leads and Partnership managers
- **Product Marketing**: Product Marketing Managers and Growth leaders
- **Smart Email Inference**: Intelligently infers email formats when direct emails aren't found

### Comprehensive Research Capabilities
- **Website Analysis**: Extracts key company information, recent announcements, and business focus
- **Reddit Intelligence**: Gathers community discussions and sentiment about target companies
- **Insight Synthesis**: Identifies 2-4 actionable personalization points per company
- **Relevance Scoring**: Prioritizes insights most relevant to your offering

### Flexible Email Styles
- **Professional**: Clear, respectful, businesslike tone with structured paragraphs
- **Casual**: Friendly, approachable, first-name basis communication
- **Cold**: Strong hook in opening, tight value proposition, minimal fluff, strong CTA
- **Consultative**: Insight-led approach with problem framing and tailored solution hypotheses

### Advanced Operator Controls
- **Scalable Targeting**: Choose 1-10 companies per outreach campaign
- **Progress Tracking**: Live stage-by-stage progress UI with clean section dividers
- **Email Management**: Download, copy, or export generated emails
- **Security-First**: API keys entered via Streamlit sidebar, never hardcoded

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_email_gtm_outreach_agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get API Keys**
   - **OpenAI API Key**: Sign up at [OpenAI Platform](https://platform.openai.com/api-keys)
   - **Exa API Key**: Get your key from [Exa Search](https://exa.ai/api)

4. **Run the application**
   ```bash
   streamlit run ai_email_gtm_outreach_agent.py
   ```

## 🎯 Usage

### Quick Start Workflow
1. **Configure API Keys**: Enter your OpenAI and Exa API keys in the Streamlit sidebar
2. **Define Targeting**: Describe your ideal customer profile and value proposition
3. **Set Parameters**: Choose number of companies (1-10) and email style preference
4. **Launch Campaign**: Click "Start Outreach" and monitor progress through four stages
5. **Review & Export**: Examine discovered companies, contacts, research insights, and generated emails

### Usage Flow Example
```
1. Targeting: "SaaS companies in fintech space, 50-500 employees, raised Series A/B"
2. Offering: "AI-powered fraud detection platform reducing false positives by 60%"
3. Companies: 5 companies
4. Style: Consultative
5. Execute: Start Outreach → Monitor Progress → Review Results
```

## 🔄 How It Works

### 1. Company Discovery Stage
```python
def create_company_finder_agent() -> Agent:
    return Agent(
        model=OpenAIChat(id="gpt-5"),
        tools=[ExaTools(category="company")],
        instructions=[
            "Use ExaTools to search for companies matching targeting criteria",
            "Return JSON with 'companies' list",
            "Each item: name, website, why_fit (1-2 lines)"
        ]
    )
```

### 2. Contact Identification Stage
- **Multi-Role Targeting**: Searches for Founder's Office, GTM leaders, Sales executives, Partnership roles
- **Email Discovery**: Uses patterns like "Company email format", "contact", "team", "leadership"
- **Smart Inference**: Infers likely emails using common formats (first.last@domain) when direct emails unavailable
- **Contact Validation**: Returns structured JSON with full_name, title, email, and inferred flag

### 3. Research Intelligence Stage
- **Website Analysis**: Extracts company information, recent announcements, business focus areas
- **Reddit Research**: Gathers community discussions, sentiment, and trending topics
- **Insight Synthesis**: Identifies 2-4 actionable personalization points per company
- **Relevance Filtering**: Prioritizes insights most applicable to your offering

### 4. Email Generation Stage
```python
def create_email_writer_agent(style_key: str = "Professional") -> Agent:
    style_instruction = get_email_style_instruction(style_key)
    return Agent(
        model=OpenAIChat(id="gpt-5"),
        instructions=[
            "Write personalized B2B outreach emails",
            style_instruction,
            "Length: 120-160 words",
            "Include 1-2 strong personalization lines",
            "Clear CTA for intro call"
        ]
    )
```

## 📦 Dependencies

### Core Framework
- **agno**: Multi-agent framework (>=2.2.10) for agent orchestration and workflow management
- **streamlit**: Web application framework (>=1.33.0) for interactive user interface
- **openai**: OpenAI API integration (>=1.30.0) for GPT-5 model access

### Search & Intelligence
- **exa_py**: Exa search API integration (>=1.0.7) for company discovery and research
- **pydantic**: Data validation (>=2.7.0) for structured agent outputs

### Database & Memory
- **SqliteDb**: Built-in Agno database for agent memory and conversation history
- **Session Management**: Persistent agent sessions across workflow stages

## 🎮 Email Style Options

### Professional Style
- **Tone**: Clear, respectful, businesslike
- **Structure**: Short paragraphs, no slang
- **Use Case**: Enterprise sales, formal business relationships

### Casual Style
- **Tone**: Friendly, approachable, first-name basis
- **Structure**: Conversational but professional
- **Use Case**: Startup environments, peer-to-peer outreach

### Cold Email Style
- **Tone**: Strong hook, tight value proposition
- **Structure**: Minimal fluff, direct approach, strong CTA
- **Use Case**: Volume outreach, unknown contacts

### Consultative Style
- **Tone**: Insight-led, problem framing
- **Structure**: Tailored solution hypotheses, soft CTA
- **Use Case**: Complex sales, strategic partnerships

## ⚙️ Configuration Options

### Campaign Parameters
- **Company Limit**: 1-10 companies per campaign for focused targeting
- **Style Selection**: Choose from 4 predefined email styles
- **Targeting Flexibility**: Custom targeting criteria and value proposition
- **Progress Monitoring**: Real-time stage completion tracking

### Technical Settings
- **Model Configuration**: Uses GPT-5 for company finding, research, and email writing
- **Contact Model**: GPT-4o for contact identification (more cost-effective for structured searches)
- **Debug Mode**: Available for agent troubleshooting and development
- **Session Persistence**: SQLite database for maintaining agent memory

### API Integration
- **OpenAI GPT-5**: Advanced language model for content generation
- **Exa Search**: Intelligent web search for company discovery and research
- **Streamlit Interface**: Interactive web application for campaign management

## 🔍 Technical Architecture

### Multi-Agent Workflow
```
GTM Outreach System
    ├── Company Finder Agent (GPT-5 + Exa)
    │   ├── Targeting Criteria Processing
    │   ├── Company Discovery via Exa Search
    │   ├── Relevance Scoring
    │   └── Structured Company Data Output
    ├── Contact Finder Agent (GPT-4o + Exa)
    │   ├── Multi-Role Contact Search
    │   ├── Email Pattern Recognition
    │   ├── Contact Validation
    │   └── Email Inference Logic
    ├── Research Agent (GPT-5 + Exa)
    │   ├── Website Content Analysis
    │   ├── Reddit Discussion Mining
    │   ├── Insight Synthesis
    │   └── Personalization Point Identification
    └── Email Writer Agent (GPT-5)
        ├── Style-Specific Template Selection
        ├── Personalization Integration
        ├── CTA Optimization
        └── Email Quality Validation
```

### Data Flow Architecture
```
User Input → Company Discovery → Contact Finding → Research Gathering → Email Generation
     ↓              ↓                ↓                ↓                  ↓
Targeting Criteria → Exa Search Results → Contact Information → Research Insights → Personalized Emails
```

### Key Components
- **ai_email_gtm_outreach_agent.py**: Main Streamlit application with multi-agent orchestration
- **Agent Memory System**: SQLite database for persistent agent sessions and learning
- **Exa Integration**: Advanced web search for company discovery and research
- **GPT-5 Intelligence**: State-of-the-art language model for content generation

## 💡 Usage Examples

### Example 1: SaaS Outreach Campaign
```
Targeting: "B2B SaaS companies, 100-1000 employees, using Salesforce CRM"
Offering: "Sales automation platform reducing manual work by 70%"
Companies: 5
Style: Professional
```

### Example 2: Startup Partnership Outreach
```
Targeting: "Early-stage fintech startups, post-seed funding, API-first approach"
Offering: "Banking infrastructure APIs with 99.9% uptime guarantee"
Companies: 3
Style: Casual
```

### Example 3: Enterprise Cold Outreach
```
Targeting: "Fortune 500 companies in retail, struggling with supply chain visibility"
Offering: "AI supply chain optimization platform with proven ROI"
Companies: 8
Style: Cold
```

### Example 4: Consultative Sales
```
Targeting: "Mid-market manufacturers, 500-5000 employees, digital transformation initiatives"
Offering: "Industry 4.0 consulting and implementation services"
Companies: 4
Style: Consultative
```

## ⚠️ Important Notes & Troubleshooting

### Model Requirements
- **GPT-5 Access**: Application uses GPT-5 model; switch to GPT-4o if unavailable in your OpenAI account
- **Rate Limiting**: Reduce number of companies if encountering API rate limits
- **Cost Awareness**: GPT-5 usage incurs higher costs than GPT-4o models

### Common Issues & Solutions
- **Stalled Stages**: Verify API keys and network connectivity
- **JSON Parsing Errors**: Rerun the stage; models occasionally add extra text around JSON
- **Email Quality**: Adjust targeting criteria for better company-offering fit
- **Contact Coverage**: Some companies may have limited publicly available contact information

### Performance Optimization
- **Batch Processing**: System processes companies in sequence for accuracy
- **Memory Persistence**: Agent sessions maintain context across workflow stages
- **Error Recovery**: Built-in retry logic for API failures and parsing errors

## 🚀 Getting Started Example

1. Start the app: `streamlit run ai_email_gtm_outreach_agent.py`
2. Enter your OpenAI and Exa API keys in the sidebar
3. Try this campaign:
   - **Targeting**: "SaaS companies in HR tech, 50-500 employees, recently raised funding"
   - **Offering**: "AI-powered employee engagement platform with 40% retention improvement"
   - **Companies**: 3
   - **Style**: Consultative
4. Click "Start Outreach" and monitor the four-stage workflow
5. Review generated emails with personalized research insights and download for your CRM

This system transforms manual prospecting into an intelligent, automated workflow that generates highly personalized outreach at scale!