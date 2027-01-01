# ARCHKIRS Revit Agent · Development roadmap

[Project overview](README.md) · [Case studies](CASE-STUDIES.md)

**Updated January 1, 2027**

**Current stage** · Active development and internal testing

**Alpha 1** · The first public release depends on the [release criteria](#release).

[Current capabilities](#capabilities) · [Alpha 1 scope](#alpha-1) · [Development sequence](#calendar) · [Release criteria](#release) · [Updates](#updates) · [Specialist programs](#specialist-programs) · [Architectural assistant](#assistant) · [AI providers](#platforms)

## Development strategy

Our goal is to give architects a professional set of tools for carrying out complex design tasks directly in Autodesk Revit through a conversation with an AI assistant.

ARCHKIRS Revit Agent (ARA) is being developed to support the full design process. The work spans the review of source material, building modeling, structural coordination, construction documentation and the revisions that follow an initial issue.

Several principles guide development.

- Expand the range of Revit operations available to the architect.
- Let ARA select the technical approach for a given task.
- Create native, editable Revit elements.
- Model building assemblies in a way that reflects design practice and construction methods.
- Check the actual result of each operation.
- Keep the architect in control of design decisions.
- Keep professional tools independent of the AI provider.
- Allow architects and practices to adapt the software to their own workflows.

Our first priority is to make the necessary Revit tools available in the installed product. We test professional workflows as those tools become available. Later releases will expand automation, personalization and learning from approved examples.

<a name="capabilities"></a>

## Where development stands

The core software connects an AI client to Revit. It can read and change model data, perform sequences of operations, manage document access, preview supported edits and inspect the results.

We are combining these capabilities into a package that an architect can install and use independently.

### How to read the status table

| Status | Meaning |
|---|---|
| 🟢 Implemented | Core functions in this area have passed internal practical tests. |
| 🟡 In development | Some functions work. Further implementation and testing are underway. |
| 🔵 Planned | The work is part of the development program. |
| ⚪ Research | We are evaluating feasibility and implementation options. |

These labels describe development progress. Each feature must qualify separately for public use.

### Capability overview

| Area | Development status |
|---|---|
| ChatGPT and Autodesk Revit integration | 🟢 Implemented |
| Reading and analyzing BIM models | 🟢 Implemented |
| Finding, filtering and grouping elements | 🟢 Implemented |
| Working with element parameters | 🟢 Implemented |
| Analyzing areas, volumes and counts | 🟢 Implemented |
| Managing documents and multiple open models | 🟡 In development |
| Architectural modeling | 🟡 In development |
| Editing existing BIM models | 🟡 In development |
| Modeling from drawings and images | 🟡 In development |
| Creating and editing families | 🟡 In development |
| Managing views and graphics | 🟡 In development |
| Preparing construction documents | 🟡 In development |
| Schedules and material takeoffs | 🟡 In development |
| Sheet layout and PDF output | 🟡 In development |
| Detailed structural modeling | 🟡 In development |
| Modeling structure and finishes separately | 🟡 In development |
| Dynamo integration | 🟡 In development |
| Multidisciplinary coordination | 🟡 In development |
| Assessing the impact of design changes | 🟡 In development |
| Carrying out complex tasks autonomously | 🟡 In development |
| Access control, recovery and data protection | 🟡 In development |
| Installation and updates | 🟡 In development |
| Site planning, terrain and landscape design | 🔵 Planned |
| Comprehensive interior design | 🔵 Planned |
| Building services design in Revit MEP | 🔵 Planned |
| Renovation and construction phases | 🔵 Planned |
| Design options | 🔵 Planned |
| Office standards and libraries | 🔵 Planned |
| Worksharing and collaboration | 🔵 Planned |
| Extended data exchange | 🔵 Planned |
| Automated modeling from point clouds | 🔵 Planned |
| Code and regulatory checks | 🔵 Planned |
| Cost analysis of design options | 🔵 Planned |
| Architectural visualization | 🔵 Planned |
| Personalization and learning | 🔵 Planned |
| Additional AI providers | 🔵 Planned |
| Multilingual interface | 🔵 Planned |
| Locally hosted language models | ⚪ Research |
| AI-assisted development of design alternatives | ⚪ Research |

<a name="alpha-1"></a>

## Phase 1 · Preparing the first public alpha

The goal is an installable version of ARA that lets an architect connect an AI service to Revit and carry out architectural work without developer tools.

We plan to include every feature implemented by the release cutoff that passes the applicable tests. A verified operation can qualify even while the larger workflow is still in development.

### 1.1 · Product architecture

**In development**

ARA is a local software package installed on the user’s computer. The work includes the following components.

- A dedicated software core for interacting with Revit.
- Local execution of modeling operations.
- A common interface for connecting language models.
- Connection management and project permissions.
- Multiple open documents and operations bound to the intended document and view, even as the user changes views.
- Detection of edits the architect makes while a task is running.
- Preservation of settings and user data across updates.
- Diagnostics and recovery after a connection failure.
- Installation, updates, repair and removal.

ARA keeps its professional tools, algorithms and settings on the user’s computer. A common interface allows us to add AI providers while retaining those local capabilities.

### 1.2 · Connecting ChatGPT

**Internal testing**

ChatGPT is the first AI platform we are testing across complete ARA workflows. The test program covers the following tasks.

- Initial setup and discovery of the available Revit tools.
- Supported connection methods, with separate tests for personal ChatGPT Plus and Pro accounts.
- Reading and analyzing a project.
- Reviewing and applying changes.
- Completing tasks autonomously within the permissions granted.
- Recovering from an interrupted connection.
- Pausing and stopping work.

The first-use experience includes an introduction on request, example tasks and built-in help.

### 1.3 · Analyzing existing BIM models

**Implemented and expanding**

ARA can retrieve and analyze project information directly in Revit. Current tools support the following tasks.

- Project structure and element searches by category, family, type and parameter.
- Inspection of the user’s selection.
- Geometry, areas, volumes and quantities.
- Rooms, levels, grids and spatial relationships.
- Parameters and materials.
- Comparisons between groups of elements and between project states.
- Inspection of linked models within the tested scope.

Further work focuses on performance in large projects and checks that combine information from several parts of a model.

### 1.4 · Architectural modeling

**In development**

We are expanding the range of architectural elements ARA can create and edit.

#### Building elements

- Levels and grids.
- Exterior walls, partitions, foundations, columns and beams.
- Floor assemblies, finish floors and ceilings.
- Flat and pitched roofs.
- Windows, doors and service openings.
- Curtain walls, stairs, railings and ramps.
- Rooms, areas and spatial zones.
- Architectural details.

#### Geometry and relationships

- Move, rotate, copy, mirror and array elements.
- Edit dimensions, profiles and boundaries.
- Join elements and revise junctions.
- Change constraints, hosts and references.
- Work with model groups.
- Create and edit materials.

Later work will extend these tools to complex architectural forms, conceptual massing, adaptive components and in-place modeling.

### 1.5 · Modeling from source documents

**In development**

A central goal is to create an editable building model from the material an architect has available. Sources may include plans, elevations, sections, sketches, PDF sets, structural drawings, photographs of an existing building, written descriptions and design briefs.

ARA should reconcile different views of the same object, establish spatial relationships, interpret dimensions and reconstruct the building using Revit elements.

Where the user enables web access, the connected AI service can help locate missing technical information in public sources. ARA should check that each source applies to the correct product, variant and revision.

Incomplete drawing sets require particular care. The workflow must distinguish documented dimensions, calculated values, estimates and assumptions. When sources disagree or a material design decision is missing, ARA should identify the issue, offer feasible options and ask the architect a focused question. Independent work can continue.

### 1.6 · Creating and editing families

**Development and practical trials**

We are developing a dedicated module for the Autodesk Revit Family Editor.

#### Geometry

- Reference planes and constraints.
- Extrusions, revolutions, blends and sweeps.
- Voids, cuts and joined geometry.
- Nested families.
- Visibility settings and levels of detail.

#### Parametric behavior

- Type and instance parameters.
- Geometric constraints and formulas.
- Creation and revision of family types.
- Material assignments.
- Verification that geometry flexes correctly as parameters change.
- Loading, updating and checking families in a project.

#### Families from manufacturers’ catalogs

We have tested the creation of a [detailed fireplace family](CASE-STUDIES.md#fireplace) from a manufacturer’s technical documentation. Separate [furniture trials](CASE-STUDIES.md#parametric-furniture) verified parametric types, materials and schedules.

The next step is a single workflow that can start with a product URL, data sheet, drawing or set of images. ARA should identify the product, extract its dimensions, build editable geometry and populate relevant information such as manufacturer, product code, finish, materials and source links.

Planned applications include furniture, plumbing fixtures, lighting, appliances, fireplaces, heating equipment, windows, doors, architectural ornament and building components.

We want the resulting families to be reusable across projects and suitable for an architectural practice’s BIM library.

### 1.7 · Modeling structure and finishes separately

**In development**

ARA should let the architect model a building in the sequence in which its components are assembled. Structure, enclosure, insulation and finishes can then be created and revised independently.

| Assembly | Separately editable components |
|---|---|
| Walls | Load-bearing wall or timber, steel, concrete or masonry structure, insulation, membranes, exterior subframing, cladding and interior finishes selected by room. |
| Floors | Joists or structural slabs, insulation, floor buildup, finish flooring and the ceiling of the room below. |
| Roofs | Supporting structure, rafters, insulated or uninsulated assemblies, waterproofing, ventilation layers, battens, counterbattens, roofing and interior finishes. |

The architect determines the assembly and the level of detail required. When the primary structure changes, ARA should identify dependent elements, determine which adjustments are needed and verify the resulting junctions.

### 1.8 · Detailed structural modeling

**In development**

The program covers two distinct workflows.

#### Modeling from the structural engineer’s documents

Reconstruct the structure from the engineer’s plans, schedules, sections and details. The scope includes foundations, load-bearing walls, columns, beams, joists, rafters, timber wall framing, studs, plates, blocking, headers and additional reinforcement.

Compare the result with the architectural model. Check junctions, bearing locations, openings and spatial conflicts. Record questions that require a decision by the design team.

#### Preparing a preliminary framing scheme

Use the architectural design and the selected construction method to explore a preliminary structural arrangement and prepare a brief for the structural engineer.

Clearly identify provisional members and assumptions. Engineering review is required before those proposals can be used in construction documents.

### 1.9 · Dynamo integration

**Development and internal testing**

ARA should select native Revit tools, the Revit API, Dynamo or a combination of them according to the task.

The program covers creating and editing Dynamo graphs, managing nodes, dependencies and inputs, reusing tested algorithms, building complex forms, updating parametric relationships and recovering from errors.

#### Facade systems

- Horizontal and vertical siding, facade panels, timber and metal cladding.
- Supporting frames, rails, corner pieces and trim around openings.
- Cuts based on the actual facade geometry.
- Material quantities, offcuts and waste.

#### Roof coverings

- Layouts for individual roofing units and sheet materials.
- Placement based on the geometry of each roof slope.
- Cuts at intersections, ridges, valleys, abutments and roof openings.
- Piece counts and material takeoffs.

After a change to the building, rerunning a layout should update affected components without creating duplicates.

### 1.10 · Construction documentation

**Active development**

Preparing professional drawing sets from the building model is a central development priority.

#### Architectural drawings

- Floor plans, roof plans, finish plans and reflected ceiling plans.
- Elevations and longitudinal and transverse sections.
- Enlarged plans, callouts, assemblies and details.
- Axonometric and perspective views.

#### Dimensions and annotations

- Exterior and interior dimension strings.
- Location dimensions for walls, columns and other structural elements.
- Sizes and locations of windows, doors and openings.
- Overall building dimensions, spot elevations and slopes.
- Element and room tags, leaders and explanatory notes.
- Section marks, elevation markers and detail references.

ARA should determine which dimensions and annotations a drawing needs, select reliable geometric references and place the information with the drawing’s purpose, scale and legibility in mind.

#### Schedules and takeoffs

- Room, window, door and finish schedules.
- Material takeoffs and structural schedules.
- Areas, volumes and item counts.
- Comparisons between schedule data and the actual model.

#### Sheet production and issue

- View graphics, templates and scales.
- Linework, fill patterns and symbols.
- Sheets, title blocks and the placement of views and schedules.
- Completeness checks, printing and PDF export.
- Visual inspection of issued drawings and reissue after a design change.

The longer-term goal is to generate complete drawing sets tailored to the building type, design stage and documentation standards of the practice.

### 1.11 · Quality control and error correction

**In development**

ARA should compare the result of its work with the original request. The planned checks cover the following areas.

- Actual geometry, dimensions, references, connections and junctions.
- Intersections, gaps and duplicate elements.
- Parameters compared with the source documents.
- Revit warnings.
- Schedules and quantities.
- Drawing layout and legibility.
- Issued PDFs compared with the current model.
- Saved models after closing and reopening.

When ARA detects a technical error, it should identify the cause, choose a correction and repeat the check. Changes to the architectural concept or decisions that require new design input go back to the architect.

### 1.12 · Autonomous architectural workflows

**Development and internal testing**

One measure of readiness is whether ARA can carry out a complete architectural assignment. Our trials follow the whole process.

1. Understand the brief.
2. Review the source documents.
3. Plan the modeling sequence.
4. Select appropriate tools and methods.
5. Build the model.
6. Prepare the drawings.
7. Verify the result.
8. Identify and correct errors.
9. Incorporate a subsequent design change.
10. Reissue and check the documents.

We also plan separate tests on unfamiliar projects to see how well proven methods transfer to new conditions. Repeatable technical solutions should become part of ARA and remain available for future projects.

<a name="calendar"></a>

## Alpha 1 development sequence

We will test existing features again in the installed product. Each end-to-end trial will record the work completed, the time spent modeling, the decisions the architect made and the checks performed afterward.

| Step | Work and verification |
|---|---|
| 1 | Test installation, ChatGPT connection, access control, first use and reconnection. |
| 2 | Connect existing Revit tools and complete a task that includes issuing drawings. |
| 3 | Test architectural modeling, element editing and the creation and verification of parametric families. |
| 4 | Test structure, finishes, timber framing, structural systems and dependencies between building elements. |
| 5 | Extend Dynamo integration and test siding and roofing layouts. |
| 6 | Model a building from drawings, prepare a drawing set, revise the model and reissue the set. |
| 7 | Resolve gaps and finalize the Alpha 1 feature list. |
| 8 | Review security, installation on independent computers, recovery, the interface, documentation and the release package. |
| 9 | Decide whether the first public alpha is ready for release. |

### End-to-end trial before release

One of the main tests will be to model a small building from architectural drawings using an ordinary ChatGPT connection and the installed ARA add-in.

The assignment includes the building structure, finishes, windows, doors and rooms, followed by plans, elevations, sections, schedules and a PDF drawing set.

The architect will then introduce a design change. ARA will need to identify affected elements, revise the model and drawings, reissue the set and verify the result after saving, closing and reopening the project.

We will report selected trials in [Case Studies](CASE-STUDIES.md).

<a name="release"></a>

## Security and release preparation

Before public distribution, we will review the software, the installer and the user experience.

### Software security

- Review source code and third-party components.
- Check installer security, file integrity and publisher identity.
- Verify document and file system access, authorization and the limits of each permission.
- Review the information sent to connected AI services.
- Test handling of invalid and incomplete requests.
- Verify that work can be stopped and recovered.
- Check that updates preserve user data.

### Access modes

| Mode | Purpose |
|---|---|
| **Read Only** | Inspect and analyze a model without changing it. |
| **Review** | Preview proposed changes and approve them before application. |
| **Autonomous** | Carry out an assignment within the permissions the user grants. |

The intended starting mode is Read Only. The user can grant additional permissions as needed.

### User interface

The release review will cover the Revit ribbon, ARA panel, buttons and icons, AI connection settings, task status, permissions, pause and stop controls, Connection Guide, developer information, help, feedback, installation and updates.

The first public version will have an English interface and documentation.

### Distribution

| Component | Planned configuration |
|---|---|
| Operating system | Windows x64 |
| Autodesk Revit | 2026.4 |
| AI integration | ChatGPT |
| Interface | English |
| Distribution | GitHub |
| Price of ARA | Free |
| License selected for ARA’s own code | [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/) |

Users should be able to install the public package independently. Autodesk Revit and the connected AI services remain subject to their providers’ terms.

### How features qualify for Alpha 1

| Release label | Meaning |
|---|---|
| **Stable** | The documented workflow has passed the required tests in the supported environment. |
| **Experimental** | A limited workflow has passed testing under specified conditions. Known limitations are documented. |
| **Preview** | The user can inspect a proposed result without applying changes. |
| **Planned** | The capability is part of the development program. |

Features that need more work will move to subsequent updates. A critical issue affecting security, data integrity or access control can delay the affected release.

<a name="updates"></a>

## Phase 2 · Updates after Alpha 1

User experience, defect reports and requests from architectural practices will help shape the next releases. The sequence below is provisional. We will refine the scope and timing as development progresses.

### Alpha 1.1 · Everyday architectural practice

#### Project setup and BIM standards

Create projects from templates, organize project structure, manage built-in and user-defined parameters, configure view templates and graphic standards, and transfer or update office standards across projects.

#### Family libraries

Find and organize families, identify duplicates, check parameters and classification, update families in existing projects, manage versions and build shared office libraries.

#### BIM audits and model maintenance

Review existing projects, errors and warnings. Identify duplicate and unused elements, assess model structure and quality, investigate performance problems and carry out approved maintenance.

#### External data

Extend DWG and DXF support, import and export Excel and CSV data, update parameters from external tables, reconcile multiple sources and expand the range of PDF drawing sets ARA can interpret.

#### Change management

Compare revisions, interpret review comments, identify affected elements and drawings, prepare revision clouds, manage sheet revisions and assemble sets for reissue.

### Alpha 1.2 · Advanced architectural modeling

#### Multistory buildings

Create and revise repeating floors, apartment types, rooms and model groups. Coordinate vertical circulation and assess the effects of changes to floor-to-floor heights on dependent elements and documents.

#### Renovation and phasing

Model existing conditions, demolition, new construction and temporary work. Manage phases and view filters, then prepare drawings for each phase.

#### Design options

Create alternative layouts, compare geometry, areas, volumes and project metrics, assess the consequences of choosing an option and incorporate the approved design into the main model.

#### Interiors

Lay out furniture and equipment, assign finishes by room, set out tile and other finish materials, model suspended and multilevel ceilings, prepare interior elevations and finish schedules, and issue coordinated interior drawing sets.

#### Site planning, terrain and landscape

- Work with surveys and coordinate systems.
- Create digital terrain models and represent existing and proposed grades.
- Position the building on the site and develop the grading plan.
- Design access drives, roads, parking, paths and paved areas.
- Model retaining walls, planting and landscape features.
- Analyze slopes, drainage and earthwork volumes.
- Prepare site drawings.

### Alpha 1.3 · Multidisciplinary coordination and collaboration

#### Coordinating discipline models

Work with linked Revit models, verify coordinates, levels and grids, and compare revisions. Check physical clashes and required installation and maintenance clearances. Prepare coordination views and sections, record issues for each discipline and verify their resolution.

#### Worksharing

Inspect worksets, determine whether elements are available for editing, account for changes by other team members, support central models and synchronization, and evaluate integration with Autodesk Construction Cloud.

#### Data exchange

Import and export IFC, exchange issues through BCF, and verify that geometry, properties and classifications remain consistent across applications.

#### Project metrics and costs

Analyze gross and usable floor areas, building volumes and area ratios. Measure material quantities, compare design alternatives and prepare preliminary cost estimates using rates supplied for the project.

<a name="specialist-programs"></a>

## Phase 3 · Specialist development programs

These programs depend on the maturity of the underlying modeling tools and the results of earlier trials. They have no fixed release dates.

### Building services design in Revit MEP

**Planned**

ARA will extend its support for mechanical, electrical and plumbing systems. Each discipline will have its own acceptance tests and specialist review.

#### Heating, ventilation and air conditioning

- Place mechanical equipment, grilles and air terminals.
- Model ductwork, piping and fittings.
- Verify system connectivity.
- Coordinate routes with architectural and structural elements.

#### Water supply and drainage

- Place plumbing fixtures and equipment.
- Model piping, risers and connections.
- Check elevations, slopes and routing.
- Prepare schedules.

#### Electrical systems and lighting

- Lay out luminaires, receptacles, switches and electrical equipment.
- Create circuits and work with distribution panels.
- Model conduit and cable trays.
- Prepare plans and schedules.

#### Engineering checks and documentation

Further work will cover discipline-specific checks, preliminary calculations and engineering documents. Relevant specialists will need to verify the methods and review design decisions.

### Scan to BIM · Automated modeling from point clouds

**Planned**

This program will focus on creating editable BIM models of existing buildings from laser scans for architectural design, renovation, restoration and existing conditions documentation.

#### Step 1 · Prepare the survey data

Connect point clouds, inspect the coordinate system, establish the building’s position and orientation, assess survey coverage and identify areas that need additional measurements.

#### Step 2 · Recognize building geometry

Identify floor levels, vertical and horizontal surfaces, walls, columns, slabs, roofs and inclined surfaces. Locate window and door openings and recognize individual architectural elements.

#### Step 3 · Build the model

Create native elements in the appropriate Revit categories, reconstruct spatial relationships, identify suitable types and create rooms. Generate existing conditions plans, elevations and sections.

#### Step 4 · Verify accuracy

Compare the model with the original point cloud. Measure deviations, check elements for plumb and level, generate deviation maps and report the accuracy achieved. Flag occluded areas and any geometry or assembly composition that the scan cannot establish reliably.

### Architectural analysis and regulatory checks

**Planned**

We plan to develop tools for checking room geometry, accessibility, egress, stairs, guards, circulation and planning constraints. Further studies will cover daylight and solar exposure, thermal and energy performance, ergonomics and preliminary environmental indicators.

Architects should be able to select the relevant country, region, building use and edition of the applicable requirements. Each report should identify the inputs, provisions applied and discrepancies found.

### Architectural visualization and presentations

**Planned**

Create perspective and axonometric views, select viewpoints, configure cameras, lighting and materials, and produce analytical diagrams, presentation plans, sections and client portfolios.

We will also explore transferring models and views to external visualization tools and integrating ARA with ARCHKIRS Rendering.

<a name="assistant"></a>

## Phase 4 · An intelligent architectural assistant

Once the core tools are in place, we plan to expand personalization, learning and independent professional work.

### Project memory

ARA should retain a structured record of the client brief, approved design decisions, structural systems, materials and equipment, agreed changes, design history, outstanding questions and user preferences.

The user should be able to review, correct or delete this information across work sessions.

### Learning from the architect’s examples

Architects will be able to share approved examples of their modeling methods, drawing standards and project workflows. ARA should identify repeatable procedures, build personal and office libraries of skills and apply verified methods to other projects.

Users will decide which data ARA may analyze and which methods it may reuse.

### An assistant inside Revit

We plan to develop an interface for working with AI directly in Revit. It will support contextual help, questions about the project, explanations of Revit tools, modeling diagnostics and practical training. Users should be able to control how frequently ARA offers advice about workflows and model quality.

### AI-assisted design alternatives

**Research**

We will explore how AI can help interpret a functional brief, develop alternative layouts, study spatial relationships, compare structural schemes, assess space efficiency and test options against project constraints.

The goal is to give the architect a reasoned comparison of alternatives. The architect makes the final design decisions.

<a name="platforms"></a>

## Language models and platforms

ARA is designed to work with multiple AI providers.

| Platform | Status |
|---|---|
| ChatGPT · OpenAI | Internal testing and Alpha 1 preparation |
| Claude · Anthropic | Planned |
| Gemini · Google | Planned |
| Grok · xAI | Planned |
| Locally hosted language models | Research |
| Other compatible AI platforms | Future consideration |

Changing providers should preserve the local ARA tools, user settings, project memory and verified working methods.

### Languages and regional settings

The first public release will use English. We plan to add interface languages, detect the language of Revit, offer a language choice during installation and let users change it later. Future work includes localized documentation, help, units and regional standards.

### Revit versions

Initial development targets Autodesk Revit 2026. We will evaluate other versions based on API compatibility, demand and test results.

## Feedback and community

Feedback from architects, BIM professionals and developers will guide future work. We plan to provide several ways to contribute and learn from other users.

- A feedback form in the ARA panel and a way to report problems directly to the developer.
- Feature requests and public discussions.
- Publication of practical trials and sharing of proven methods.
- A library of demonstration projects and examples.

Users should be able to inspect diagnostic information before sending it. Project files and confidential information must remain under their control.

## Case studies

We will regularly publish selected trials that show how AI can contribute to professional architectural work.

| Study | Status |
|---|---|
| [Structural framing from PDF drawings](CASE-STUDIES.md#structural-framing) | Earlier Revit MCP implementation · 2–3 hours of modeling, estimated |
| [A fireplace family from a manufacturer’s drawing](CASE-STUDIES.md#fireplace) | ARA development module · About 13 minutes to the first saved RFA · [Download the verified family](https://github.com/archkirs/ara-revit/raw/refs/heads/main/samples/rumford-1500b/Renaissance%20Rumford%201500B.rfa) |
| [Parametric furniture families](CASE-STUDIES.md#parametric-furniture) | Experimental tools · About 90 seconds to model the table, estimated |
| Architectural modeling from a design brief | Partially tested |
| Automated production of construction documents | Partially tested |
| Detailed timber framing | In development |
| Facade cladding and roofing | In development |
| Reconstructing a building from incomplete drawings | End-to-end tests planned |
| Modeling an existing building from a point cloud | Planned |

Each study will describe the assignment, source material, work performed, difficulties, decisions and verification results. Where we have permission, we intend to share demonstration models, families, drawings and other material for independent review.

## How the roadmap will evolve

We will update this roadmap as capabilities mature and architects report their experience. Priorities depend on technical readiness, relationships between features, practical test results and the value of each capability in everyday design work.

We expect to progress through public alpha releases and beta testing toward the first stable release.

Our long-term goal is to support architects from the first design concept through a coordinated set of construction documents.

---

**ARCHKIRS Revit Agent** · [ARCHKIRS](https://archkirs.site) · [About the developer](https://archkirs.site/en/about) · [Web & AI](https://archkirs.site/en/web-ai)
