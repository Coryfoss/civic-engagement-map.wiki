

# Civic Engagement Map Updates - Overview

## Project Updates: Geometry Validation and Dynamic Enhancements

### Introduction
This page outlines recent updates to the **Civic Engagement Map** project. These updates focus on improving the accuracy and reliability of district geometries, dynamic rendering features, and overall functionality.

Key progress includes:
- Validating and correcting district boundary files using external tools.
- Enhancing map styling and geometry handling for better user experience.
- Introducing troubleshooting workflows for common errors.

---

## Tools and Resources
During this phase, we utilized several tools to validate and refine the GeoJSON files and to test the updated geometries:
- [**[OSM Boundaries](https://osm-boundaries.com/map)**](https://osm-boundaries.com/map): A useful tool for extracting state and district boundary data.
- [**[GeoJSON.io](https://geojson.io/)**](https://geojson.io/): Instrumental in visualizing and editing GeoJSON files for validation.

---

## New Features and Enhancements

### 1. Geometry Validation and Correction
- Validated district boundaries in `mn-cd1-precincts.json` through `mn-cd8-precincts.json`.
- Corrected issues like invalid `GeometryCollection` and replaced them with `Polygon` or `MultiPolygon` geometries.
- Verified corrected boundaries visually using [[GeoJSON.io](https://geojson.io/)](https://geojson.io).

#### Example of Updated Geometry:
```json
{
  "type": "Feature",
  "properties": {
    "DISTRICT": "7"
  },
  "geometry": {
    "type": "Polygon",
    "coordinates": [
      [
        [-96.85, 49.38], [-95.15, 49.38], [-95.15, 47.1], [-96.85, 47.1], [-96.85, 49.38]
      ]
    ]
  }
}
```

---

### 2. Dynamic GeoJSON Processing
- Implemented a robust workflow to handle diverse geometry types (`Polygon`, `MultiPolygon`, `GeometryCollection`) dynamically.
- Flattened and converted `GeometryCollection` into valid `Polygon` or `MultiPolygon` types for rendering.

#### Code Example:
```typescript
const processGeometry = (geometryData: any) => {
  const allPolygons = geometryData.features.reduce((acc: number[][][][], feat: GeometryFeature) => {
    const geometry = feat.geometry;
    if (geometry.type === 'Polygon') {
      acc.push(geometry.coordinates as number[][][]);
    } else if (geometry.type === 'MultiPolygon') {
      acc.push(...(geometry.coordinates as number[][][][]));
    } else if (geometry.type === 'GeometryCollection' && geometry.geometries) {
      geometry.geometries.forEach(g => {
        if (g.type === 'Polygon') {
          acc.push(g.coordinates as number[][][]);
        } else if (g.type === 'MultiPolygon') {
          acc.push(...(g.coordinates as number[][][][]));
        }
      });
    }
    return acc;
  }, []);

  return {
    type: 'MultiPolygon' as const,
    coordinates: allPolygons,
  };
};
```

---

### 3. Improved Map Styling
- Enhanced styling for better visibility at different zoom levels.
- Districts dynamically adjust their styling based on zoom, improving clarity without overwhelming the user at higher zoom levels.

#### Example Styling:
```typescript
const districtStyle = (feature: any, zoom: number) => {
  const baseStyle = {
    fillColor: getDistrictColor(feature.properties.DISTRICT),
    fillOpacity: 0.3,
    className: 'district-boundary',
  };

  if (zoom >= 9) {
    return {
      ...baseStyle,
      weight: 0.25,
      opacity: 1,
      color: 'black',
    };
  }

  return {
    ...baseStyle,
    weight: 0,
    opacity: 0,
  };
};
```

---

### 4. Troubleshooting Workflow
To address common rendering issues, we introduced a step-by-step troubleshooting guide:

#### Common Issues:
1. **Small or Incorrect District Shapes**:
   - Problem: Districts appear as small squares or incomplete shapes.
   - Solution: Validate and replace GeoJSON geometries using [[GeoJSON.io](https://geojson.io/)](https://geojson.io).

2. **Layer Control Issues**:
   - Problem: Duplicate district renderings or layers not toggling correctly.
   - Solution: Use unique keys for each GeoJSON layer and verify the layer panel logic.

3. **Styling Inconsistencies**:
   - Problem: District boundaries not styled consistently.
   - Solution: Ensure zoom-dependent styling is implemented correctly.

#### Debugging Tools:
- **Browser Developer Tools**: Check fetch requests and inspect errors in the console.
- **[[GeoJSON.io](https://geojson.io/)](https://geojson.io/)**: Visualize and validate district boundaries.
- **[[Mapshaper](https://mapshaper.org/)](https://mapshaper.org/)**: Simplify large GeoJSON files and ensure correctness.

---

## Next Steps
This project is evolving with new features and goals:

1. **Enhanced UI**:
   - Add selection functionality for users to locate districts.
   - Improve tooltip information for better engagement.

2. **Expanded Features**:
   - Add precinct-level data for more granular insights.
   - Integrate time-series voter turnout analysis.

3. **Performance Optimization**:
   - Simplify complex GeoJSON geometries using tools like [[Mapshaper](https://mapshaper.org/)](https://mapshaper.org/).
   - Reduce the memory footprint of large district files.

4. **GeoJSON Automation**:
   - Automate validation and correction of GeoJSON files before deploying.
   - Develop scripts for preprocessing large or inconsistent files.

---

```mermaid
gantt
    title Next Steps Roadmap
    dateFormat  YYYY-MM-DD
    section UI Improvements
    Selection Functionality       :a1, 2025-01-15, 30d
    Enhanced Tooltips         :a2, after a1, 20d
    
    section Data Integration
    Precinct Data            :b1, 2025-02-15, 45d
    Voter Turnout Analysis   :b2, after b1, 30d
    
    section Optimization
    Geometry Simplification  :c1, 2025-03-01, 25d
    Memory Optimization      :c2, after c1, 20d
    
    section Automation
    Validation Scripts       :d1, 2025-04-01, 35d
    Preprocessing Pipeline   :d2, after d1, 25d
```

## Resources
Here are the tools that proved invaluable during this phase:
- [[OSM Boundaries](https://osm-boundaries.com/map)](https://osm-boundaries.com/map): Extracting district and state boundary data.
- [[GeoJSON.io](https://geojson.io/)](https://geojson.io/): Validating and editing GeoJSON files.
- [[Mapshaper](https://mapshaper.org/)](https://mapshaper.org/): Simplifying large files and ensuring proper geometry.

---

This page reflects the ongoing progress of the **Civic Engagement Map**. Stay tuned for further updates as new tasks and features are implemented.

---
