![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/logo.png "logo")

An automation tool that transforms legacy Oracle Forms applications into modern .NET 9 Blazor Web Apps with full type safety, validation, and API endpoints.

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regog.PNG "original")

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regoff.PNG" width="32%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regai.PNG" width="32%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/regcl.PNG" width="32%" />
</p>

## Overview

This migration pipeline addresses the critical need to modernize legacy Oracle Forms applications without losing business logic or user experience. The tool automatically parses Oracle Forms XML exports and generates complete, compilable .NET 9 Blazor Web Apps with equivalent functionality.

### Key Features

- **Automated XML Parsing**: Intelligent extraction of forms structure, validation rules, and business logic
- **Dual Generation Modes**: LLM-powered (Claude/OpenAI) or template-based generation
- **Type-Safe Models**: Automatic C# model generation with proper data annotations
- **Modern UI Components**: Blazor EditForm with validation, input components, and responsive design
- **Complete CRUD APIs**: RESTful endpoints with OpenAPI documentation
- **Database Integration**: EF Core 9 with SQLite/InMemory providers
- **Validation Pipeline**: Automated quality checks and migration reports
- **🆕 AI Agent Integration**: Extensible architecture for CrewAI, MCP, and Roo Code workflows

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/sixpoint.png "6 graph")

## Technical Architecture

### Pipeline Components

```mermaid
graph LR
    A[Oracle Forms XML] --> B[Parser]
    B --> C[Schema]
    C --> D[Generator]
    D --> E[Blazor Project]
    E --> F[Validation & QA]
```

1. **XML Parser**: Extracts forms metadata, field definitions, validation rules, and triggers
2. **Schema Normalizer**: Converts Oracle Forms structure to neutral schema format
3. **Label Association Engine**: Intelligently maps form labels to input fields using spatial and semantic analysis
4. **Code Generator**: Produces complete .NET 9 projects using modern patterns
5. **Validation Engine**: Ensures migration quality and completeness

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/pipeline.png "pipeline")

## 🤖 Next-Generation AI Agent Integration

### Architectural Evolution: From Single-Agent to Multi-Agent Orchestration

This pipeline represents the foundational architecture for enterprise-scale AI agent collaboration. The current implementation demonstrates core concepts that scale naturally into production multi-agent systems.

#### **Model Context Protocol (MCP) Integration**

**Current Implementation**: Direct API integration for code generation
**MCP Evolution**: Standardized protocol for tool and resource sharing

```python
# Future MCP Server Architecture
class FormsMigrationMCPServer:
    def __init__(self):
        self.tools = {
            "parse_oracle_forms": self.parse_forms_xml,
            "generate_blazor_component": self.generate_component,
            "validate_migration": self.run_validation,
            "analyze_business_logic": self.extract_triggers
        }

    def expose_resources(self):
        return {
            "forms_schema": self.current_schema,
            "migration_patterns": self.pattern_library,
            "validation_rules": self.quality_metrics
        }
```

**Value Proposition**:

- **Universal Tool Access**: Any MCP-compatible agent can leverage Forms parsing capabilities
- **Context Persistence**: Migration knowledge shared across agent sessions
- **Ecosystem Integration**: Native integration with VSCode, Claude Desktop, and enterprise tools

#### **CrewAI Multi-Agent Orchestration**

**Current Limitation**: Sequential, single-threaded processing
**CrewAI Enhancement**: Specialized agent teams with role-based collaboration

```yaml
# Future Agent Crew Configuration
migration_crew:
  agents:
    - name: "Forms Analyzer"
      role: "Legacy System Expert"
      goal: "Parse and categorize Oracle Forms components"
      tools: [forms_parser, schema_extractor, trigger_analyzer]

    - name: "Architecture Designer"
      role: "Modernization Strategist"
      goal: "Map legacy patterns to modern Blazor equivalents"
      tools: [pattern_matcher, ui_designer, api_architect]

    - name: "Code Generator"
      role: "Full-Stack Developer"
      goal: "Generate production-ready Blazor applications"
      tools: [blazor_generator, ef_modeler, api_builder]

    - name: "Quality Assurance"
      role: "Migration Validator"
      goal: "Ensure functional parity and code quality"
      tools: [test_runner, validator, performance_analyzer]

  process: "hierarchical" # Manager coordinates specialized teams
  memory: true # Persistent context across migrations
```

**Operational Benefits**:

- **Parallel Processing**: Multiple forms analyzed simultaneously
- **Specialized Expertise**: Each agent optimized for specific domain knowledge
- **Adaptive Learning**: Crew performance improves with each migration project
- **Human-in-the-Loop**: Seamless escalation for complex business logic decisions

#### **Roo Code Autonomous Development Integration**

**Current Approach**: Generate-and-validate workflow
**Roo Code Enhancement**: Continuous, context-aware development

```python
# Future Roo Code Integration
class AutonomousMigrationAgent:
    def __init__(self):
        self.memory_bank = MigrationMemoryBank()
        self.context_manager = ProjectContextManager()

    async def autonomous_migration(self, forms_xml):
        # Roo Code maintains project context across iterations
        await self.setup_project_context(forms_xml)

        # Iterative development with memory persistence
        while not self.migration_complete():
            generated_code = await self.generate_next_component()
            test_results = await self.run_validation_tests()

            if test_results.failed:
                await self.debug_and_refine(test_results)

            # Update memory bank with learnings
            self.memory_bank.store_pattern(
                pattern=self.current_pattern,
                solution=generated_code,
                validation=test_results
            )
```

**Strategic Advantages**:

- **Contextual Memory**: Each migration builds on previous project learnings
- **Self-Healing Code**: Automatic debugging and refinement cycles
- **Enterprise Integration**: Direct integration with CI/CD and development workflows
- **Continuous Improvement**: Migration quality improves autonomously over time

### Hybrid Human-AI Collaboration Model

```mermaid
graph TB
    subgraph "Human Expertise"
        H1[Business Logic Review]
        H2[Architecture Decisions]
        H3[Quality Approval]
    end

    subgraph "AI Agent Layer"
        A1[Forms Parser Agent]
        A2[Code Generator Agent]
        A3[Validation Agent]
        A4[Integration Agent]
    end

    subgraph "MCP Protocol Layer"
        M1[Tool Registry]
        M2[Resource Repository]
        M3[Context Manager]
    end

    H1 -.->|Guidance| A1
    A1 -->|Tools| M1
    A2 -->|Code| M2
    A3 -->|Results| H3
    M3 -->|Context| A4
```

### Migration to Production Agent Architecture

**Phase 1**: Current pipeline (✅ Completed)

- Single-agent generation with template/LLM modes
- Basic validation and quality checks
- Proof-of-concept for Oracle Forms transformation

**Phase 2**: MCP Integration (🔄 Development Ready)

- Expose migration tools as MCP servers
- Enable cross-agent resource sharing
- Integration with Roo Code and enterprise IDEs

**Phase 3**: CrewAI Orchestration (📋 Planned)

- Deploy specialized agent teams
- Implement hierarchical task delegation
- Add human-in-the-loop approval workflows

**Phase 4**: Autonomous Operations (🚀 Vision)

- Self-improving migration quality
- Enterprise-scale parallel processing
- Continuous legacy system modernization

### Generated Project Structure

```
ProjectName/
├── ProjectNameApp.csproj          # .NET 9 Web App project file
├── Program.cs                     # Blazor Web App hosting configuration
├── App.razor                      # Root component with routing
├── Components/
│   ├── Layout/MainLayout.razor    # Application layout
│   └── ProjectNameForm.razor      # Main form component
├── Models/ProjectNameRecord.cs    # Type-safe data model
├── Data/ProjectNameContext.cs     # EF Core DbContext
├── Api/ProjectNameApi.cs          # Minimal API endpoints
├── wwwroot/css/site.css          # Modern styling
└── .mcp/                         # 🆕 MCP Integration
    ├── tools.json               # Exposed migration tools
    └── resources.json           # Shared project resources
```

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/structure.PNG "structure")

## Quick Start

### Prerequisites

- Python 3.11+
- .NET 9 SDK (optional, for compilation testing)
- API key for Claude or OpenAI (for LLM generation)

## Extracting Oracle Forms to XML

```powershell
Get-ChildItem ".\Forms\*.fmb" | ForEach-Object {
    & "C:\Oracle\Middleware\Oracle_Home\forms\templates\scripts\frmf2xml.bat" OVERWRITE=YES $_.FullName
}
```

### Installation

```bash
# Clone repository
git clone <repository-url>
cd forms-migration-pipeline

# Setup Python environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
cp .env.example .env
# Edit .env with your API keys
```

### Configuration

```env
# LLM Provider (claude or openai)
PROVIDER=claude
CLAUDE_API_KEY=your_key_here
OPENAI_API_KEY=your_key_here

# Generation mode (true for LLM, false for templates)
USE_LLM=true

# Database provider
DEFAULT_DB=sqlite

# 🆕 Agent Framework Integration
ENABLE_MCP=false           # Enable MCP server mode
ENABLE_CREWAI=false        # Enable multi-agent orchestration
ROO_CODE_INTEGRATION=false # Enable Roo Code autonomous mode
```

### Usage

1. **Place Oracle Forms XML exports** in `input/xml-files/`
2. **Run the migration pipeline**:
   ```bash
   python scripts/migration_pipeline.py
   ```
3. **Find generated projects** in `output/blazor-projects/`

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/process.png "process")

## Migration Examples

### Customer Homepage Form

**Source Oracle Form**: Traditional client-server interface with multiple navigation buttons

**Generated Blazor App**: Modern web application with:

- Server-side rendering with interactive components
- Responsive button grid layout
- Integrated interest calculator with real-time validation
- Action logging with database persistence
- RESTful API endpoints

### Before & After: Form Modernization

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailsog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailscl.PNG" width="49%" />
</p>

### Field Mapping Intelligence

The pipeline automatically handles complex field mappings:

| Oracle Forms Property  | Blazor Component              | Validation                 |
| ---------------------- | ----------------------------- | -------------------------- |
| `DataType="Number"`    | `<InputNumber>`               | `[Range]` attributes       |
| `DataType="Date"`      | `<InputDate>` with `DateOnly` | Date validation            |
| `Required="true"`      | `[Required]` attribute        | Client & server validation |
| `MaximumLength="50"`   | `[StringLength(50)]`          | Length validation          |
| `ItemType="List Item"` | `<InputSelect>`               | Dropdown with options      |

## Generation Modes Comparison

### LLM-Powered Generation vs Template-Based

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/comp.png "comp")

**Original**

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/managerog.PNG "process")

**Offline and Anthropic**

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/manageroff.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/managercl.PNG" width="49%" />
</p>

## Advanced Features

### Label Association Algorithm

The pipeline uses sophisticated spatial and semantic analysis to map form labels to input fields:

1. **Spatial Analysis**: Considers X/Y positioning and canvas relationships
2. **Semantic Matching**: Fuzzy string matching with domain-specific synonyms
3. **Conflict Resolution**: Ensures one-to-one label-field relationships
4. **Quality Scoring**: Ranks associations by confidence level

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/algo.png "algo")

### Validation Pipeline

Comprehensive quality assurance ensures migration accuracy:

```mermaid
graph LR
    A[Generated Project] --> B[File Structure Check]
    B --> C[Component Analysis]
    C --> D[API Validation]
    D --> E[Report]
```

**Validation Metrics**:

- File completeness (required project files)
- Input field detection and mapping
- Validation rule preservation
- API endpoint generation
- Compilation readiness

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/valid.PNG "validation")

## Technology Stack Comparison

### From Legacy to Modern

- **Oracle Forms Era**: Client-server, desktop-only, proprietary
- **Migration Bridge**: Automated transformation pipeline
- **Modern Blazor**: Web-based, responsive, cloud-ready, open-source

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/stack.png "stack")

## Database Provider Options

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/data.png "databases")

## Real-World Migration Showcase

### OpenAI

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/loginog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/loginai.PNG" width="49%" />
</p>

### Anthropic

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailsog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/detailscl.PNG" width="49%" />
</p>

### Offline

<p float="left">
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/transog.PNG" width="49%" />
  <img src="https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/transoff.PNG" width="49%" />
</p>

## Troubleshooting

### Common Issues

**XML Parsing Errors**:

- Verify XML file validity and Oracle Forms export format
- Check for special characters in field names or labels

**LLM Generation Failures**:

- Verify API key configuration
- Check rate limits and model availability
- Fallback to template mode if needed

**Compilation Errors**:

- Ensure .NET 9 SDK is installed
- Check generated using statements and namespaces
- Review validation attribute requirements

### Debug Mode

Enable verbose logging:

```bash
DEBUG=true python scripts/migration_pipeline.py
```

## Future Roadmap

![alt text](https://github.com/LudovicLaf/forms-migration-pipeline2/blob/main/media/road.png "roadmap")

### 🎯 Enterprise AI Agent Roadmap

**1**: MCP Server Implementation

- Expose migration tools as standardized MCP services
- Integration with Claude Desktop and VSCode
- Resource sharing for cross-project learning

**2**: CrewAI Multi-Agent Architecture

- Deploy specialized agent teams for parallel processing
- Implement hierarchical task coordination
- Add human-in-the-loop approval workflows

**3**: Roo Code Autonomous Integration

- Context-aware project development
- Self-healing code generation and refinement
- Enterprise CI/CD pipeline integration

**4**: Production-Scale Deployment

- Enterprise security and compliance features
- Scalable cloud deployment architecture
- Advanced analytics and performance monitoring

## License

This project and all associated intellectual property are proprietary and confidential. All rights reserved. Unauthorized use, reproduction, or distribution is strictly prohibited.

## Support

For technical questions, licensing inquiries, or enterprise support, please contact our team directly.

---

**Transform decades of Oracle Forms investment into modern web applications. From legacy desktop to cloud-native in minutes, not months.**

**🚀 Ready for enterprise-scale AI agent orchestration and autonomous development workflows.**
