# Polarion-JIRA Integration UML Diagrams

This folder contains editable versions of the Polarion-JIRA integration architecture diagram in multiple formats compatible with popular online editors.

## Files

| File | Format | Online Editor |
|------|--------|---------------|
| `polarion-jira-integration.puml` | PlantUML | [PlantUML Online Editor](https://www.plantuml.com/plantuml/uml/) |
| `polarion-jira-integration.mmd` | Mermaid | [Mermaid Live Editor](https://mermaid.live/) |
| `polarion-jira-integration.drawio` | Draw.io XML | [Draw.io / diagrams.net](https://app.diagrams.net/) |

## How to Edit

### PlantUML (`.puml`)
1. Go to [plantuml.com/plantuml/uml](https://www.plantuml.com/plantuml/uml/)
2. Copy-paste the contents of `polarion-jira-integration.puml`
3. Click "Submit" to render
4. Edit the text to modify the diagram

### Mermaid (`.mmd`)
1. Go to [mermaid.live](https://mermaid.live/)
2. Copy-paste the contents of `polarion-jira-integration.mmd`
3. The diagram renders live as you type
4. Export as PNG, SVG, or share a link

### Draw.io / diagrams.net (`.drawio`)
1. Go to [app.diagrams.net](https://app.diagrams.net/)
2. Choose "Open Existing Diagram"
3. Upload `polarion-jira-integration.drawio`
4. Drag and drop elements to edit visually
5. Export to PNG, SVG, PDF, etc.

## Diagram Description

The diagram shows two integration cases:

### Case 1: Polarion to JIRA with Lynxwork as tierce server
```
[POLARION SERVER] <=> OSLC <=> [CLIENT POLARION] <=> OSLC <=> [LYNXWORK SERVER] <=> REST <=> [CLIENT JIRA] <- REST <- [JIRA SERVER]
```

### Case 2: JIRA to Polarion, direct link with Lynxwork Plugin
```
[JIRA SERVER] -> REST -> [CLIENT JIRA] <=> OSLC <=> [CLIENT POLARION] -> OSLC -> [POLARION SERVER]
```

### Components
- **IT Zone (Engineer's PC):** Employee Browser, Polarion Client, Jira Client
- **BBP Local Security Domain:** Polarion ALM, Lynxwork JIRA OSLC Gateway
- **Internet / AWS Cloud (Amazon):** Jira Digital (Atlassian Platform)

### Protocols
- **SSO** - Single Sign-On authentication
- **OSLC** - Open Services for Lifecycle Collaboration
- **HTTPS & REST** - Secure HTTP with REST API calls
