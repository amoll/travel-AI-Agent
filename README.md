# AI-Powered Travel Planner 🌍✈️

An intelligent travel planning application that uses AI to create personalized travel experiences. The app combines flight search, destination research, and itinerary planning using AI agents and external APIs.

## Architecture Flow

```mermaid
graph TD
    A[User Interface] --> B[Input Collection]
    B --> C[Travel Details]
    B --> D[Preferences]
    
    C --> C1[Location]
    C --> C2[Dates]
    C --> C3[Activities]
    
    D --> D1[Budget]
    D --> D2[Flight Class]
    D --> D3[Hotel Rating]

    subgraph AI_Processing
        E[Researcher Agent]
        F[Planner Agent]
        G[Hotel Finder Agent]
    end

    subgraph External_Services
        H[SerpAPI]
        I[Google Gemini]
    end

    B --> AI_Processing
    AI_Processing --> External_Services
    External_Services --> J[Results Processing]
    J --> K[User Display]

    K --> K1[Flight Options]
    K --> K2[Hotel & Restaurant Info]
    K --> K3[Personalized Itinerary]
```

## Features

- **Smart Flight Search**: Finds and compares flight options using SerpAPI
- **AI-Powered Research**: Analyzes destinations and provides relevant information
- **Personalized Itineraries**: Creates custom travel plans based on preferences
- **Hotel & Restaurant Recommendations**: Suggests accommodations and dining options
- **Interactive UI**: User-friendly interface with real-time updates

## Technologies Used

- **Frontend**: Streamlit
- **AI Model**: Google Gemini
- **APIs**: 
  - SerpAPI for flight and hotel data
  - Google Gemini for AI processing
- **Python Libraries**:
  - `streamlit`
  - `agno`
  - `serpapi`

## Setup

1. **Install Dependencies**:
```bash
pip install streamlit serpapi agno
```

2. **Environment Variables**:
```bash
set SERPAPI_KEY=your_serp_api_key
set GOOGLE_API_KEY=your_google_api_key
```

3. **Run Application**:
```bash
streamlit run travelagent.py
```

## Project Structure

```
travel-agent/
│
├── travelagent.py        # Main application file
├── README.md            # Project documentation
├── requirements.txt     # Dependencies
└── .env                # Environment variables (create this)
```

## AI Agents

1. **Researcher Agent**
   - Gathers destination information
   - Analyzes climate and culture
   - Identifies attractions and activities

2. **Planner Agent**
   - Creates detailed itineraries
   - Optimizes schedules
   - Balances activities and rest

3. **Hotel & Restaurant Finder**
   - Searches accommodations
   - Finds dining options
   - Provides booking information

## Usage

1. Enter travel details (source, destination, dates)
2. Select preferences (budget, class, rating)
3. Add activity preferences
4. Click "Generate Travel Plan"
5. View personalized results:
   - Flight options with booking links
   - Hotel and restaurant recommendations
   - Day-by-day itinerary

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Push to the branch
5. Create a Pull Request

## License

MIT License

## Acknowledgments

- SerpAPI for flight data
- Google Gemini for AI processing
- Streamlit for the UI framework