# Minnesota Political Engagement Mapping Tool

## Project Overview
This tool aims to increase political engagement among minority populations in Minnesota through interactive geographic visualization and data analysis. The project supports the MN-DFL and Black Political Action group's mission to enhance representation and participation in the political process for underrepresented communities.

### Mission Statement
To provide data-driven, geographically-focused resources that help identify and engage underrepresented populations in Minnesota's political process, ultimately influencing policies and decisions that directly impact their lives.

## Technical Stack

### Backend Infrastructure
- **Database**: PostgreSQL
- **Hosting**: Render
- **Version Control**: GitHub
- **Runtime Environment**: Node.js

### Frontend Technologies
- **Framework**: React with TypeScript
- **Build Tool**: Vite with SWC
- **Mapping Library**: Leaflet (with heatmap capabilities)
- **Development Environment**: Visual Studio Code on Windows 11

### AI/ML Components
- **Natural Language Processing**: OpenAI integration
- **Language Models**: LLM for query processing and analysis

## Current Implementation

### Interactive Map Component
The current implementation focuses on a robust mapping interface using Leaflet with React. Key features include:

1. **District Visualization**
- Interactive congressional district overlays
- Dynamic color coding for different metrics
- Toggleable layer controls for different data views

2. **Navigation Controls**
```typescript
<MapContainer
  center={[44.95, -93.25]}
  zoom={8}
  zoomControl={false}
  style={{ height: '100%', width: '100%' }}
>
  // Various mapping components
</MapContainer>
```

3. **Data Integration**
- GeoJSON support for district boundaries
- Population demographics display
- Voter turnout visualization

### User Interface Elements
The interface combines several interactive components:
- Layer toggling for different data views
- Navigation controls for map manipulation
- Information popups for district details

## Planned Features

### Data Integration
1. Minnesota Secretary of State GeoJSON Integration
- Source: https://www.sos.state.mn.us/election-administration-campaigns/data-maps/geojson-files/
- Implementation: Direct GeoJSON loading for precise boundary definitions

### Metrics to be Tracked
1. **Voter Status**
   - Registered voters
   - Unregistered eligible voters
   - Historical turnout

2. **Demographics**
   - Immigration status
   - Incarceration data
   - Economic indicators

3. **Engagement Metrics**
   - Political participation rates
   - Community organization membership
   - Event attendance

### User Interface Improvements
1. **Map Adjustments**
   - Optimize map positioning relative to navigation
   - Set Minnesota-specific zoom constraints
   - Implement responsive design for various screen sizes

2. **Natural Language Interface**
   - Implementation of text-based queries
   - Integration with OpenAI for query processing
   - Context-aware response generation

## Development Roadmap

### Immediate Tasks
1. Adjust map positioning to prevent navigation overlap
2. Integrate Minnesota SOS GeoJSON files
3. Implement state-specific zoom constraints

### Medium-term Goals
1. Develop NLP query processing
2. Create demographic data overlays
3. Implement heatmap visualizations

### Long-term Objectives
1. Full metrics integration
2. Community engagement tracking
3. Predictive analytics for engagement opportunities

## Technical Implementation Details

### Map Configuration
Current map implementation uses Leaflet with React bindings:
```typescript
const [districtData, setDistrictData] = useState<FeatureCollection<Polygon, DistrictProperties> | null>(null);
const [selectedLayer, setSelectedLayer] = useState('turnout');
const [timeframe, setTimeframe] = useState('2024');
```

### Data Structure
District properties interface:
```typescript
interface DistrictProperties {
  DISTRICT: string;
  POPULATION: string;
  TURNOUT: string;
  DEMOGRAPHICS: {
    WHITE: number;
    BLACK: number;
    HISPANIC: number;
    ASIAN: number;
    OTHER: number;
  };
}
```

## Contribution Guidelines

### Code Style
- Use TypeScript for all new components
- Maintain consistent documentation
- Follow React best practices
- Implement proper error handling

### Data Security
- Ensure proper handling of sensitive demographic data
- Implement appropriate access controls
- Regular security audits

## Project Goals and Impact

### Community Engagement
- Increase political participation in underrepresented communities
- Provide data-driven insights for engagement strategies
- Enable targeted resource allocation

### Measurable Outcomes
1. Increased voter registration rates
2. Higher political event participation
3. More diverse community representation
4. Enhanced policy awareness

## Future Considerations
1. Mobile application development
2. Real-time data updates
3. Integration with additional data sources
4. Enhanced predictive modeling
5. Community feedback integration

## Resources and References
1. Minnesota Secretary of State GeoJSON resources
2. Census demographic data
3. Voting rights documentation
4. Community organization directories