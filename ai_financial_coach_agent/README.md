# 💰 AI Financial Coach Agent

An advanced personal financial advisor powered by Google's ADK (Agent Development Kit) framework. This comprehensive multi-agent system provides personalized financial analysis, recommendations, and actionable strategies based on your income, expenses, debts, and financial goals with interactive visualizations and automated insights.

## 🚀 Features

### Multi-Agent Financial Analysis System
- **Budget Analysis Agent**: Analyzes spending patterns, identifies optimization opportunities, and recommends budget adjustments
- **Savings Strategy Agent**: Creates personalized emergency fund strategies and savings allocation plans
- **Debt Reduction Agent**: Develops optimized debt payoff strategies using avalanche and snowball methods
- **Coordinated Intelligence**: Agents work together to provide holistic financial guidance

### Comprehensive Expense Analysis
- **CSV Upload Support**: Import bank statements and transaction data for automated analysis
- **Manual Entry Option**: Input expenses directly through the interface for quick analysis
- **Automated Categorization**: Smart expense categorization with pattern detection
- **Visual Breakdown**: Interactive charts showing spending distribution by category
- **Transaction Timeline**: Date-based analysis of spending patterns

### Intelligent Savings Recommendations
- **Emergency Fund Calculator**: Determines optimal emergency fund size based on monthly expenses
- **Goal-Based Allocation**: Custom savings strategies for different financial objectives
- **Automation Techniques**: Practical methods for consistent saving habits
- **Progress Tracking**: Milestone recommendations and progress monitoring

### Advanced Debt Management
- **Multi-Debt Analysis**: Handles multiple debts with varying interest rates and balances
- **Strategy Comparison**: Side-by-side analysis of avalanche vs. snowball methods
- **Payoff Timeline Visualization**: Clear timelines showing debt-free dates for each strategy
- **Interest Savings Calculation**: Quantifies total interest savings from optimized strategies

### Interactive Data Visualizations
- **Plotly Integration**: Professional-grade interactive charts and graphs
- **Expense Pie Charts**: Visual breakdown of spending categories
- **Income vs. Expenses**: Clear comparison charts for budget analysis
- **Debt Comparison Graphs**: Visual representation of different payoff strategies
- **Progress Metrics**: Real-time tracking of financial improvements

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_financial_coach_agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get Google API Key**
   - Sign up for Google AI Studio: https://aistudio.google.com/apikey
   - Create a free Gemini API key
   - Create a `.env` file:
     ```env
     GOOGLE_API_KEY=your_api_key_here
     ```

4. **Run the application**
   ```bash
   streamlit run ai_financial_coach_agent.py
   ```

## 🎯 Usage

### Getting Started
1. **Launch the application** using the command above
2. **Configure API access** by adding your Google API key
3. **Input financial data** through CSV upload or manual entry
4. **Set financial goals** and debt information
5. **Receive personalized recommendations** from the AI financial coach

### CSV File Format
The application accepts CSV files with these required columns:
```csv
Date,Category,Amount
2024-01-01,Housing,1200.00
2024-01-02,Food,150.50
2024-01-03,Transportation,45.00
```

**Column Specifications:**
- **Date**: Transaction date in YYYY-MM-DD format
- **Category**: Expense category (Housing, Food, Transportation, Entertainment, etc.)
- **Amount**: Transaction amount (supports currency symbols and comma formatting)

A template CSV file can be downloaded directly from the application's sidebar.

### Input Methods
1. **CSV Upload**: Import existing transaction data for comprehensive analysis
2. **Manual Entry**: Input individual transactions through the web interface
3. **Goal Setting**: Define savings targets, emergency fund goals, and debt information
4. **Debt Details**: Enter multiple debts with balances, interest rates, and minimum payments

## 🔄 How It Works

### 1. Data Collection & Processing
- **File Upload Processing**: Parses CSV files and validates transaction data
- **Data Cleaning**: Handles currency formatting, date parsing, and category normalization
- **Pattern Recognition**: Identifies spending patterns and trends over time
- **Statistical Analysis**: Calculates averages, totals, and spending distributions

### 2. Multi-Agent Analysis Framework
- **Budget Analysis Agent**:
  - Examines income vs. expenses ratios
  - Identifies spending categories exceeding recommendations
  - Suggests budget optimizations and cost-cutting measures
- **Savings Strategy Agent**:
  - Calculates optimal emergency fund size (3-6 months expenses)
  - Recommends savings allocation across different goals
  - Provides automation techniques for consistent saving
- **Debt Reduction Agent**:
  - Analyzes all debts with interest rates and balances
  - Compares avalanche (high interest first) vs. snowball (low balance first) methods
  - Calculates payoff timelines and total interest savings

### 3. Visualization & Reporting
- **Interactive Charts**: Plotly-powered visualizations for clear data presentation
- **Comparative Analysis**: Side-by-side strategy comparisons
- **Progress Tracking**: Visual progress indicators and milestone achievements
- **Actionable Insights**: Specific, implementable financial recommendations

### 4. Personalized Recommendations
- **Pydantic Model Validation**: Structured output schemas ensure consistent, reliable recommendations
- **Context-Aware Advice**: Recommendations tailored to individual financial situations
- **Goal-Oriented Planning**: Strategies aligned with user-defined financial objectives
- **Implementation Guidance**: Step-by-step instructions for putting recommendations into action

## 📦 Dependencies

### Core Framework
- **google-adk**: Google Agent Development Kit (v0.1.0) for multi-agent coordination
- **streamlit**: Interactive web application framework (>=1.28.0)
- **pandas**: Data analysis and manipulation library (>=2.0.0)
- **numpy**: Numerical computing support (v1.26.4)

### Visualization & Analysis
- **plotly**: Interactive charting and visualization library (>=5.15.0)
- **matplotlib**: Additional plotting capabilities (>=3.7.0)

### Utilities
- **python-dotenv**: Environment variable management (>=1.0.0)
- **asyncio**: Asynchronous programming support (>=3.4.3)
- **pydantic**: Data validation and settings management for structured outputs

## 💡 Key Features Deep Dive

### Budget Analysis Capabilities
- **Spending Pattern Analysis**: Identifies recurring expenses and unusual spending spikes
- **Category Optimization**: Recommends specific areas for cost reduction
- **Budget Rebalancing**: Suggests optimal allocation across expense categories
- **Income Utilization**: Analyzes how effectively income is being used

### Savings Strategy Intelligence
- **Emergency Fund Sizing**: Calculates appropriate emergency fund based on monthly expenses and risk factors
- **Goal-Based Savings**: Creates separate strategies for different financial objectives
- **Automation Recommendations**: Suggests automatic transfer amounts and schedules
- **Investment Readiness**: Determines when to transition from savings to investment strategies

### Debt Reduction Analytics
- **Strategy Comparison**: Mathematical analysis of different debt payoff approaches
- **Interest Rate Optimization**: Prioritizes high-interest debts for maximum savings
- **Payment Scheduling**: Recommends optimal payment amounts and timing
- **Progress Tracking**: Monitors debt reduction progress and adjusts strategies

### Visualization Components
- **Expense Distribution Charts**: Clear breakdown of spending by category
- **Trend Analysis**: Time-based spending pattern identification
- **Debt Payoff Projections**: Visual timelines for debt-free dates
- **Progress Dashboards**: Real-time tracking of financial improvements

## ⚙️ Configuration Options

### Financial Input Settings
- **Income Configuration**: Multiple income sources with frequency options
- **Expense Categories**: Customizable expense categorization system
- **Debt Management**: Support for multiple debt types with varying terms
- **Goal Definition**: Flexible financial goal setting and prioritization

### Analysis Parameters
- **Time Periods**: Configurable analysis periods (monthly, quarterly, yearly)
- **Risk Tolerance**: Adjustable risk factors for emergency fund calculations
- **Strategy Preferences**: User preference settings for debt reduction methods
- **Automation Level**: Customizable automation recommendations

## 🔍 Technical Architecture

### Multi-Agent System
```
Google ADK Framework
    ├── Budget Analysis Agent
    │   ├── Spending Pattern Recognition
    │   ├── Category Analysis
    │   └── Optimization Recommendations
    ├── Savings Strategy Agent
    │   ├── Emergency Fund Calculator
    │   ├── Goal-Based Planning
    │   └── Automation Techniques
    └── Debt Reduction Agent
        ├── Strategy Comparison Engine
        ├── Interest Rate Optimization
        └── Payoff Timeline Calculator
```

### Data Flow Architecture
```
User Input → Data Processing → Multi-Agent Analysis → Visualization → Recommendations
    ↓              ↓                    ↓                ↓             ↓
CSV/Manual → Pandas DataFrame → ADK Agents → Plotly Charts → Actionable Insights
```

### Key Components
- **ai_financial_coach_agent.py**: Main Streamlit application with multi-agent orchestration
- **Pydantic Models**: Structured data schemas for consistent agent outputs
- **Google ADK Integration**: Advanced multi-agent coordination and analysis
- **Plotly Visualizations**: Interactive charts and financial dashboards

## 🚀 Getting Started Example

1. Start the app: `streamlit run ai_financial_coach_agent.py`
2. Download template CSV from sidebar and add your transaction data
3. Upload your expenses CSV or manually enter key financial information
4. Input monthly income, savings goals, and debt details
5. Review AI-generated analysis with budget recommendations, savings strategies, and debt payoff plans
6. Implement suggested strategies and track progress over time

The system provides comprehensive financial coaching that adapts to your unique situation and goals!