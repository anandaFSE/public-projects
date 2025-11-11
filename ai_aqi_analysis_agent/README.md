# 🌬️ AI AQI Analysis Agent

An intelligent multi-agent system that provides comprehensive air quality analysis and personalized health recommendations. This sophisticated application combines real-time air quality data extraction using Firecrawl with AI-powered health advisory services via OpenAI's GPT-4o, helping users make informed decisions about outdoor activities and health precautions.

## 🚀 Features

### Multi-Agent Architecture
- **AQI Data Extraction Agent**: Intelligent web scraping and real-time data processing using Firecrawl
- **Health Recommendation Agent**: AI-powered analysis using OpenAI GPT-4o for personalized health advice
- **Structured Data Processing**: Pydantic models for robust data validation and type safety
- **Dual Interface Support**: Both Streamlit and Gradio implementations for user preference

### Comprehensive Air Quality Monitoring
- **Air Quality Index (AQI)**: Overall air quality rating with health implications
- **Particulate Matter Analysis**: PM2.5 and PM10 concentration levels with health impact assessment
- **Carbon Monoxide (CO) Monitoring**: Toxic gas concentration tracking for safety
- **Weather Correlation**: Temperature, humidity, and wind speed data integration
- **Real-time Data Extraction**: Live data from aqi.in with timestamp validation

### Intelligent Health Analysis
- **Personalized Recommendations**: Tailored advice based on medical conditions and planned activities
- **Activity Safety Assessment**: Risk evaluation for specific outdoor activities (jogging, cycling, etc.)
- **Optimal Timing Suggestions**: Best times for outdoor activities based on air quality patterns
- **Health Impact Analysis**: Detailed assessment of current conditions on respiratory and cardiovascular health
- **Medical Condition Consideration**: Special guidance for asthma, allergies, and other sensitivities

### Advanced Data Processing
- **Structured Data Schemas**: Pydantic models ensuring data accuracy and type safety
- **Geographic URL Formatting**: Intelligent handling of various location formats worldwide
- **Error Handling**: Graceful fallback for missing or invalid data sources
- **Caching Awareness**: Alerts users about potential data caching limitations

## 🛠️ Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd ai_aqi_analysis_agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Get API Keys**
   - **OpenAI API Key**: Sign up at [OpenAI Platform](https://platform.openai.com/api-keys)
   - **Firecrawl API Key**: Get your key from [Firecrawl Dashboard](https://www.firecrawl.dev/app/api-keys)

4. **Configure API Keys**
   ```bash
   # Option 1: Environment Variables
   export OPENAI_API_KEY="your_openai_api_key"
   export FIRECRAWL_API_KEY="your_firecrawl_api_key"

   # Option 2: Use in-app configuration (recommended)
   ```

## 🎯 Usage

### Streamlit Interface (Recommended)
```bash
streamlit run ai_aqi_analysis_agent_streamlit.py
```

### Gradio Interface
```bash
python ai_aqi_analysis_agent_gradio.py
```

### Basic Usage Flow
1. **Configure API Keys**: Enter your OpenAI and Firecrawl API keys in the sidebar
2. **Set Location**: Specify city, state (optional), and country
3. **Personal Details**: Add any medical conditions and planned outdoor activity
4. **Get Analysis**: Click analyze to receive comprehensive health recommendations
5. **Review Results**: Examine air quality data, health impacts, and safety suggestions
6. **Export Report**: Download personalized recommendations for future reference

## 🔄 How It Works

### 1. Data Extraction Pipeline
The AQI Analyzer uses intelligent web scraping to extract real-time air quality data:

```python
class AQIAnalyzer:
    def __init__(self, firecrawl_key: str) -> None:
        self.firecrawl = FirecrawlApp(api_key=firecrawl_key)

    def fetch_aqi_data(self, city: str, state: str, country: str) -> Dict[str, float]:
        url = self._format_url(country, state, city)
        response = self.firecrawl.extract(
            urls=[f"{url}/*"],
            params={
                'prompt': 'Extract current real-time AQI, temperature, humidity, wind speed, PM2.5, PM10, and CO levels',
                'schema': ExtractSchema.model_json_schema()
            }
        )
```

### 2. Structured Data Validation
Pydantic models ensure data accuracy and type safety:

```python
class ExtractSchema(BaseModel):
    aqi: float = Field(description="Air Quality Index")
    temperature: float = Field(description="Temperature in degrees Celsius")
    humidity: float = Field(description="Humidity percentage")
    wind_speed: float = Field(description="Wind speed in kilometers per hour")
    pm25: float = Field(description="Particulate Matter 2.5 micrometers")
    pm10: float = Field(description="Particulate Matter 10 micrometers")
    co: float = Field(description="Carbon Monoxide level")
```

### 3. AI-Powered Health Analysis
The Health Recommendation Agent provides personalized insights:

```python
class HealthRecommendationAgent:
    def __init__(self, openai_key: str) -> None:
        self.agent = Agent(
            model=OpenAIChat(
                id="gpt-4o",
                name="Health Recommendation Agent",
                api_key=openai_key
            )
        )

    def get_recommendations(self, aqi_data: Dict[str, float], user_input: UserInput) -> str:
        prompt = self._create_prompt(aqi_data, user_input)
        response: RunOutput = self.agent.run(prompt)
        return response.content
```

### 4. Intelligent Geographic Processing
The system handles various location formats automatically:

```python
def _format_url(self, country: str, state: str, city: str) -> str:
    country_clean = country.lower().replace(' ', '-')
    city_clean = city.lower().replace(' ', '-')

    if not state or state.lower() == 'none':
        return f"https://www.aqi.in/dashboard/{country_clean}/{city_clean}"

    state_clean = state.lower().replace(' ', '-')
    return f"https://www.aqi.in/dashboard/{country_clean}/{state_clean}/{city_clean}"
```

## 📦 Dependencies

### Core Framework
- **agno**: Multi-agent framework (>=2.2.10) for AI agent orchestration
- **openai**: OpenAI API integration for GPT-4o health analysis
- **firecrawl-py**: Advanced web scraping and data extraction (v1.9.0)

### UI Frameworks
- **streamlit**: Primary web interface framework (automatically installed)
- **gradio**: Alternative web interface option (v5.9.1)

### Data Processing
- **pydantic**: Data validation and type safety for structured outputs
- **dataclasses**: Python dataclass support for user input models

## 🌍 Usage Examples

### Example 1: Morning Jog Assessment
```
Location: Mumbai, Maharashtra, India
Medical Conditions: None
Planned Activity: 30-minute morning jog at 6 AM

Expected Output:
- Current AQI: 156 (Unhealthy)
- Recommendation: Postpone outdoor exercise until evening
- Alternative: Indoor workout or wait for AQI < 100
```

### Example 2: Asthma-Sensitive Activity Planning
```
Location: Delhi, Delhi, India
Medical Conditions: Asthma, respiratory sensitivity
Planned Activity: 2-hour outdoor photography session

Expected Output:
- PM2.5 Level: 89 μg/m³ (Very High)
- Health Risk: High risk for respiratory conditions
- Recommendation: Wear N95 mask, take frequent breaks indoors
```

### Example 3: International Location Analysis
```
Location: Los Angeles, California, United States
Medical Conditions: Allergies to pollutants
Planned Activity: Cycling for 1 hour

Expected Output:
- Air Quality: Good (AQI: 45)
- UV Index: Moderate
- Recommendation: Safe for cycling, consider morning hours
```

## 📊 Data Sources & Coverage

### Primary Source: AQI.in
- **URL Pattern**: `https://www.aqi.in/dashboard/{country}/{state}/{city}`
- **Global Coverage**: Major cities worldwide with air quality monitoring stations
- **Update Frequency**: Real-time data with periodic updates
- **Metrics Available**: AQI, PM2.5, PM10, CO, temperature, humidity, wind speed

### Data Extraction Method
- **Firecrawl Integration**: Advanced web scraping with AI-powered content extraction
- **Schema Validation**: Structured data extraction using Pydantic models
- **Error Handling**: Graceful fallback for missing or invalid data
- **Geographic Flexibility**: Handles locations with and without state specifications

## ⚠️ Limitations & Considerations

### Data Accuracy Considerations
- **Caching Effects**: Firecrawl may return cached data that doesn't reflect real-time values
- **Rate Limiting**: API rate limits may affect data freshness
- **Source Dependency**: Relies on aqi.in availability and data quality
- **Update Delays**: Data may be 15-30 minutes behind real-time conditions

### Geographic Coverage
- **Supported Regions**: Limited to locations available on aqi.in platform
- **URL Format Sensitivity**: Requires proper location name formatting
- **State Requirements**: Some regions require state specification, others don't
- **International Variations**: Different countries may have varying data availability

### Technical Limitations
- **Internet Dependency**: Requires stable internet connection for data extraction
- **API Costs**: Both OpenAI and Firecrawl usage incur operational costs
- **Response Time**: Analysis may take 10-30 seconds depending on data availability
- **Rate Limits**: Subject to API provider rate limiting policies

## 🔧 Configuration Options

### API Integration Settings
- **OpenAI Model**: GPT-4o for advanced health analysis
- **Firecrawl Extraction**: Real-time web scraping configuration
- **Timeout Settings**: Configurable request timeout parameters
- **Error Handling**: Graceful degradation for API failures

### User Interface Options
- **Streamlit Features**: Rich visualizations, expandable data sections, export capabilities
- **Gradio Alternative**: Simplified interface for basic analysis needs
- **Debug Mode**: Detailed logging for troubleshooting and development

## 🔍 Technical Architecture

### Multi-Agent System
```
AI AQI Analysis System
    ├── AQI Data Extraction Agent (Firecrawl)
    │   ├── Geographic URL Formation
    │   ├── Real-time Web Scraping
    │   ├── Data Validation & Processing
    │   └── Error Handling & Fallbacks
    └── Health Recommendation Agent (GPT-4o)
        ├── Personalized Analysis
        ├── Medical Condition Assessment
        ├── Activity Risk Evaluation
        └── Actionable Recommendations
```

### Data Flow Architecture
```
User Input → Location Processing → Data Extraction → AI Analysis → Health Recommendations
     ↓              ↓                   ↓              ↓                ↓
Location Info → URL Formation → Firecrawl API → OpenAI GPT-4o → Personalized Report
```

### Key Components
- **ai_aqi_analysis_agent_streamlit.py**: Primary Streamlit application with rich UI features
- **ai_aqi_analysis_agent_gradio.py**: Alternative Gradio interface for simplified usage
- **Pydantic Models**: Structured data schemas for AQI data and user input validation
- **Multi-Agent Orchestration**: Coordinated workflow between extraction and analysis agents

## 🚀 Getting Started Example

1. Start the Streamlit app: `streamlit run ai_aqi_analysis_agent_streamlit.py`
2. Enter your API keys in the sidebar configuration
3. Try this analysis:
   - **City**: New Delhi
   - **State**: Delhi
   - **Country**: India
   - **Medical Conditions**: Mild asthma
   - **Planned Activity**: Morning walk for 45 minutes
4. Click "Analyze Air Quality" and review:
   - Real-time AQI data extraction
   - Health impact assessment
   - Personalized safety recommendations
   - Optimal timing suggestions for outdoor activities

This system empowers users to make informed decisions about outdoor activities based on real-time air quality data and personalized health considerations!