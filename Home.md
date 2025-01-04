# Minnesota Political Engagement Mapping Tool

## Project Overview
A prototype tool leveraging Natural Language Processing to create map-based analytics for enhancing minority population engagement with the MN-DFL and Black Political Action group. The focus is on active political engagement through geographic visualization of demographic and political data.

### Mission Statement
To provide resources and support for underrepresented individuals to participate in the political process, influencing policies and decisions that directly impact their lives.

## Technical Stack

### Core Technologies
- React 19.0.0
- TypeScript 5.7.2
- Vite 6.0.6 with SWC
- Node.js
- PostgreSQL (pg 8.13.1)

### Development Environment
- Visual Studio Code
- Windows 11
- ESLint 9.17.0

### Frontend Dependencies
- react-dom 19.0.0
- @shadcn/ui 0.0.4
- @radix-ui/react-slider 1.2.2

### Mapping Technologies
- leaflet 1.9.4
- react-leaflet 5.0.0
- leaflet-draw 1.0.4
- leaflet.heat 0.2.0

### Backend & API
- express 4.21.2
- axios 1.7.9
- cors 2.8.5
- openai 4.77.0
- dotenv 16.4.7

### Build & Development Tools
- @vitejs/plugin-react 4.3.4
- @vitejs/plugin-react-swc 3.7.2
- TypeScript ESLint configuration

## Current Implementation Status

### Map Interface Features
Currently implementing basic map functionality:
- Congressional district visualization
- Layer controls
- Navigation elements
- Base map configuration

### Data Integration Goals
Planning to incorporate data metrics including:
- Immigration status
- Incarceration data
- Registered/unregistered voters
- Active engagement metrics
- Additional metrics as identified

## Immediate Development Focus

### Map Functionality
1. Adjust map positioning to prevent navigation overlap
2. Integration of Minnesota Secretary of State GeoJSON files from:
   https://www.sos.state.mn.us/election-administration-campaigns/data-maps/geojson-files/
3. Implementation of Minnesota-specific zoom constraints

### User Interface
- Text prompt interface utilizing NLP/LLM for logic
- Intuitive controls for data layer toggling
- Responsive design considerations

## Technical Implementation Notes

### Map Configuration
Current implementation utilizes react-leaflet with custom controls:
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

### Heat Map Capability
Using leaflet.heat for visualization of:
- Population density
- Voter turnout
- Engagement metrics

### Drawing Tools
Incorporating leaflet-draw for:
- Custom area selection
- District analysis
- Geographic targeting

## Project Goals

### Primary Objectives
1. Create an accessible tool for visualizing political engagement data
2. Support minority population participation in political processes
3. Provide data-driven insights for community outreach
4. Enable geographic-based analysis of participation metrics

### Technical Objectives
1. Implement natural language query processing
2. Develop responsive map visualizations
3. Create efficient data update mechanisms
4. Ensure secure handling of demographic data

## Next Steps
1. Map positioning adjustments
2. GeoJSON integration
3. Implementation of zoom constraints
4. Development of NLP query handling
5. Integration of initial demographic datasets

## Infrastructure
- Version Control: GitHub
- Hosting: Render
- Database: PostgreSQL
- API Integration: OpenAI for NLP functionality
