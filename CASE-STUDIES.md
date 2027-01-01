# ARCHKIRS Revit Agent · Case studies

[Project overview](README.md) · [Development roadmap](ROADMAP.md)

**How much can an architect get done in the time available?**

An architect can spend hours translating a product drawing into a Revit family or tracing an engineer’s framing plans. We are developing ARCHKIRS Revit Agent (ARA) so the architect can describe the task, confirm key decisions and work directly with the resulting Revit elements.

| Study | Time | What that time covers |
|---|---:|---|
| 01 · [Structural framing from PDF drawings](#structural-framing) | **2–3 hours** | Estimated time to model the framing in a copy of the architectural project. |
| 02 · [From a product name to a Revit family](#fireplace) | **About 13 minutes** | From an empty Family Editor to the first saved fireplace family. |
| 03 · [Parametric furniture](#parametric-furniture) | **About 90 seconds** | Estimated time to create the parametric table family. |

[Download the Rumford 1500B family for Revit (.rfa)](https://github.com/archkirs/ara-revit/raw/refs/heads/main/samples/rumford-1500b/Renaissance%20Rumford%201500B.rfa) · [How to open and place it](samples/rumford-1500b/README.md)

The framing and table times are the architect’s estimates. The fireplace time comes from the modeling log. The times describe individual trials. Source research, later refinement, drawing production and independent verification are outside these modeling times. Each study identifies the software used, including earlier ARCHKIRS tools and experimental ARA modules.

[Upcoming studies](#upcoming-studies) · [Testing methodology](#testing-methodology)

---

<a name="structural-framing"></a>

## 01 · Structural framing from PDF drawings

**About 2–3 hours to model the framing** · Architect’s estimate

The engineer supplied three PDF sheets. In a working copy of the architectural model, we built the framing for coordination. The final selection contained **382 elements**. This let the architect review the junctions in context and take specific questions back to the engineer. The study used an earlier ARCHKIRS Revit MCP implementation.

| Study details | Description |
|---|---|
| Date | December 18, 2026 |
| Software | Autodesk Revit 2026 |
| AI | ChatGPT |
| Integration | Earlier ARCHKIRS Revit MCP implementation |
| Inputs | Architectural BIM model and structural drawings in PDF format |
| Building type | Single-family residence |
| Status | Study completed |

### 1. The assignment

The structural engineer issued plans, sections, member designations and sizes for a house that the architect had already modeled in Revit. The structural package arrived as PDFs, with no accompanying structural model.

To coordinate the two disciplines, the design team needed to see how the engineer’s framing would fit within the architectural model. We set out to reconstruct that framing with AI assistance.

### 2. Objectives

- Interpret the structural PDFs and relate them to the existing Revit model.
- Establish the position of each structural member in three dimensions.
- Create the corresponding Revit elements.
- Check how the structural scheme fits the architecture.
- Identify junctions and conditions that require further review.
- Prepare drawings for discussion with the structural engineer.

### 3. Source material

The study used the architectural BIM model and three structural sheets. They covered the main load-bearing elements, floor and roof framing layouts, beam marks, member sizes, support locations, sections and engineering notes.

We worked in a separate copy of the architectural model prepared for coordination.

### 4. Interpreting the drawings

The first step was to compare the structural drawings with the geometry in Revit. We checked grid alignment, the position of members relative to walls, floor and roof elevations, span directions, beam locations, section sizes and bearing conditions.

The review also examined how framing related to architectural openings and which elements belonged to the existing building or to the proposed work.

We identified suitable Revit categories, families and types for the members shown in the drawings.

### 5. Building the framing model

The work included primary and secondary beams, floor joists, roof framing, rafters and headers over window and door openings.

Member geometry, orientation, elevation and bearing followed the information available in the structural documents. We also studied preliminary door headers where the design needed clarification.

We tracked members based on confirmed information separately from provisional proposals. Full timber stud wall framing was outside the scope of this assignment.

### 6. Coordination findings

#### A beam projected beyond the exterior wall

When we placed a beam at its specified section size, part of it extended beyond the outer face of the wall. The discrepancy became apparent when we examined the architectural and structural geometry together in 3D.

The team identified two questions for coordination.

- Could the structural engineer revise the proportions of the beam section while meeting the required structural capacity?
- Could the architect revise the thickness or buildup of the exterior wall?

We marked the projection on the coordination plan and section. Both the wall geometry and the specified beam section remained unchanged pending a decision by the architect and structural engineer.

#### Beam supports needed clarification

Comparing the framing layout with the walls revealed locations where bearing conditions required clarification. At several points, existing walls suggested additional support options.

We prepared questions for the engineer about the role of those walls and whether they could form part of the load-bearing system.

#### A door opening changed during the study

The architect widened a door opening while coordination was underway. We reviewed the corresponding header again and flagged the need to revise the structural detail.

The change provided a practical test of how an architectural edit can affect related structural elements.

### 7. Preparing the coordination drawings

We created ten views in Revit to explain the framing layout and the conditions requiring review.

| View | Count |
|---|---:|
| Plans | 3 |
| Sections | 6 |
| 3D views | 1 |
| **Total** | **10** |

We adjusted structural visibility and architectural graphics, added tags and notes, cut sections through the areas of concern and highlighted the proposals under review. The views were arranged on a coordination sheet and exported to PDF for discussion with the engineer.

### 8. Checking the existing drawing set

Adding hundreds of members to a model can change the appearance of drawings the architect has already prepared.

We checked **111 sheets and 313 view placements**. After adjusting visibility, a second check confirmed that the coordination elements were visible only on the designated coordination sheets at the time of review.

### 9. Results

| Measure | Result |
|---|---:|
| Structural source sheets reviewed | 3 |
| Framing elements in the final coordination selection | **382** |
| Structural coordination views prepared | 10 |
| Existing project sheets checked | 111 |
| View placements checked | 313 |
| PDF coordination drawings prepared | Yes |
| Questions identified for the design team | Yes |

### 10. What the study established

The study showed how an AI-assisted workflow could translate structural information from PDFs into Revit elements positioned within an existing architectural model.

The most useful result was a specific design question the architect and engineer could examine together before construction. The plan and section showed exactly where the beam projected beyond the wall, while preserving both disciplines’ original design information.

#### Next steps for ARA

We are using this work to develop support for a wider range of structural drawings, alignment with existing models, detailed timber wall framing, comparison of structural revisions, updates to modeled members, issue registers and coordination drawings.

Repeating the entire assignment through the installed ARA add-in is a separate planned test.

---

<a name="fireplace"></a>

## 02 · From a product name to a Revit family

**About 13 minutes to the first saved RFA** · Renaissance Rumford 1500B

The architect expected to spend several hours modeling this fireplace by hand. The starting point was the product name. ChatGPT located the manufacturer’s technical drawing and the architect confirmed it. ChatGPT then used the experimental ARA Family Authoring module to build an editable family directly in Revit.

[**Download Renaissance Rumford 1500B.rfa**](https://github.com/archkirs/ara-revit/raw/refs/heads/main/samples/rumford-1500b/Renaissance%20Rumford%201500B.rfa) · [Loading instructions](samples/rumford-1500b/README.md)

Open the file in the Revit Family Editor or use **Insert → Load Family** in a project. The sample represents one fixed product size. You can inspect the geometry, place the fireplace on a level and see how it fits the room.

### How we measured the time

The modeling log records **12 minutes 49 seconds** between the empty-editor check and the first saved RFA. The refined version was saved **20 minutes 30 seconds** after that same starting point. Finding the source drawing, agreeing on it and checking the family in a separate project are outside the 13-minute figure.

| Study details | Description |
|---|---|
| Date | December 31, 2026 |
| Software | Autodesk Revit 2026.4 |
| Technology | ARA Family Authoring, an internal development module |
| Inputs | Manufacturer’s technical drawing in PDF format and public product documentation |
| Revit category | Generic Models |
| Output | RFA |
| Status | Family reopened, placed and checked in a separate project on January 1, 2027 |

### 1. The assignment

Architects often select a product for which no suitable Revit family is available. A manufacturer may provide photographs, specifications, installation instructions and dimensioned drawings, leaving the architect to model the product from those sources.

We used a **Renaissance Rumford 1500B wood-burning fireplace** to test whether AI and the ARA Family Authoring module could create a detailed Revit family from this kind of documentation.

[Manufacturer’s product page for the Rumford 1500](https://icc-rsf.com/fireplace/renaissance/rumford-1500/)

### 2. Objectives

- Interpret the manufacturer’s technical documentation and reconstruct the geometry.
- Look for missing dimensions in publicly available product information.
- Build a detailed family with native Revit tools.
- Assign materials to individual components.
- Measure the resulting geometry, correct deviations and save the RFA.

### 3. Reading the source material

The primary source was the manufacturer’s technical drawing **EF-RR1500B**. We examined the front elevation, plan, overall dimensions, body shape, flue collar location and individual components.

We consulted the manufacturer’s public catalog for additional information about the firebox. The work required converting imperial dimensions to metric units and comparing measurements across views.

### 4. Resolving conflicting dimensions

#### Width of the front face

The drawing gave an overall front width of 59⅛ inches. The plan dimension from the centerline to one edge was 29½ inches.

| Measurement | Value |
|---|---:|
| Stated overall width | 59⅛ in |
| Twice the stated half-width | 59 in |
| Difference | ⅛ in (3.175 mm) |

We used the stated overall width and kept the face centered on the axis of symmetry.

#### Body height

The technical drawing and product page also gave different height figures. For the body up to the upper shoulder, we used the dimension on the drawing for the specific 1500B variant.

We recorded these decisions and the remaining assumptions during modeling.

### 5. Building the family

We worked directly in the Revit Family Editor. Native Revit geometry included solid extrusions, blends, revolutions, sweeps, voids and cuts.

The family included the outer body, front assembly, firebox and lining, glass door, trim, smoke chamber, flue collar, lower stand, supports, projecting components and hardware.

We located the family origin on the centerline of the front face at the level of the supports. This gives an architect a useful reference when positioning the fireplace relative to a finished wall.

### 6. Key dimensions

| Feature | Dimension |
|---|---:|
| Front width | 1,501.775 mm |
| Body width behind the front face | 1,339.85 mm |
| Depth from front face to rear stop | 825.5 mm |
| Body height to upper shoulder | 2,225.675 mm |
| Lower stand height | 133.35 mm |
| Opening width | 1,060.45 mm |
| Opening height | 1,066.8 mm |
| Visible glass width | 946.15 mm |
| Visible glass height | 927.1 mm |
| Flue diameter | 304.8 mm |

The precision of the metric values reflects conversion from the original dimensions. Where the main drawing lacked internal dimensions, we used supplementary documentation and recorded architectural assumptions. The representation of concealed parts reflects the level of detail needed for architectural modeling.

### 7. Materials

We created and assigned **11 Revit materials** to distinguish the components in architectural views, sections and visualizations.

### 8. Checking and correcting the geometry

After the first modeling pass, we measured the resulting geometry. We paid particular attention to how the projections on the body related to its angled surfaces.

An additional check revealed a discrepancy in the position of the rear stops.

| Measurement | Value |
|---|---:|
| Required distance | 501.650 mm |
| First measured distance | 505.205 mm |
| Deviation | **3.555 mm** |

We reviewed the geometry again, measuring perpendicular to the sloping faces of the body. The correction changed the profiles of eight components.

The other **284 solids** retained their geometry and element IDs. Repeat measurements confirmed the intended distance of 501.65 mm at the corrected stops.

This tested whether the module could correct a specific part of a complex family while preserving the surrounding geometry.

### 9. Results

| Measure | Result |
|---|---:|
| Solid extrusions | 280 |
| Blends | 10 |
| Revolutions | 1 |
| Sweeps | 1 |
| Void extrusions | 1 |
| Solids after the cut | **292** |
| Materials | **11** |
| Dimensional checks | **24** |
| Revit warnings when the saved geometry was checked | 0 |
| Saved family format | RFA |

We checked dimensions, component positions, openings and material assignments. Two of the 24 dimensional checks used values adopted as modeling assumptions.

### 10. Limits of the study

The result is an architectural reconstruction of a single product variant with fixed overall dimensions and editable geometry. The study did not create a full set of parametric constraints or additional product sizes.

Some internal and concealed details rely on assumptions. Refer to the manufacturer’s current installation documents for installation decisions.

### 11. Checking the file you can download

On January 1, 2027, we loaded the family into a clean metric project and opened it for editing from that project. We saved a separate copy without the original workstation’s project paths or named text-table references. We then moved the RFA into an empty folder and opened it on its own.

We loaded that copy into a second clean project, placed one instance, saved the project, closed it and reopened it. All **292 solids** matched the reference geometry, including the cut through the top plate. The assignments of all **11 materials** were preserved. Instance FP-01 appeared in four views and the schedule. Revit reported no model warnings.

Neither keynotes nor assembly codes are assigned to this family. The project kept its own table settings. No accompanying text files are required. We performed these checks with a separate local Revit API test in Revit 2026.4 on one computer.

### 12. What the study established

The trial demonstrated a workflow for creating a detailed family from a manufacturer’s documentation with ARA’s development tools. It covered comparison of sources, identification of conflicting dimensions, native Revit geometry, material assignment, measurement, targeted correction and saving an RFA.

#### Next steps for ARA

We plan to bring document analysis, geometry creation and parametric behavior together in one workflow. An architect should be able to start with a product link or technical documents, then choose the required level of detail, parameters, materials and product information.

#### Try the family in Revit

[Download the verified RFA](https://github.com/archkirs/ara-revit/raw/refs/heads/main/samples/rumford-1500b/Renaissance%20Rumford%201500B.rfa) · [Read the sample notes](samples/rumford-1500b/README.md) · [View the manufacturer’s product page](https://icc-rsf.com/fireplace/renaissance/rumford-1500/)

---

<a name="parametric-furniture"></a>

## 03 · Parametric furniture families

**About 90 seconds to create the parametric table family** · Architect’s estimate

We started with the dimensions and the relationship between the tabletop and the legs. The result was a Revit family with editable dimensions. We then tested two types, placed both in a project and verified the furniture schedule. The estimate covers the initial family creation. The follow-up tests are described separately below.

| Study details | Description |
|---|---|
| Date | December 2026 |
| Software | Autodesk Revit 2026.4 |
| Technology | Experimental ARA Family Editor tools |
| Revit category | Furniture |
| Outputs | RFA and RVT |
| Status | Internal trial completed |

### 1. The assignment

An architect needs to be able to change the dimensions of a furniture family, assign materials, select different types and rely on the information in the project schedule.

We tested whether ARA could create a parametric family, manage its geometric relationships and check its behavior after loading it into a project. We chose a rectangular table with four legs because every component has a straightforward geometry that can be measured independently.

### 2. Objectives

- Create a furniture family with dimensional relationships and multiple types.
- Assign different materials to the components.
- Test whether edits to one type leave the other type intact.
- Load the family into Revit and place multiple instances.
- Create a furniture schedule.
- Verify the saved family and project after reopening both files.

### 3. Building the parametric model

The family comprised a tabletop and four legs. Parameters controlled the overall table height, top thickness and leg height.

The family used the following relationship.

**Leg height = Overall table height − Top thickness**

Changing the overall height or top thickness should resize the legs to preserve the specified height of the table. Separate material assignments allowed the top and legs to have different finishes.

### 4. Creating the family types

The final trial used two types of the same family. A01 and A02 were the marks of the placed instances.

| Parameter | A01 | A02 |
|---|---:|---:|
| Family type | H735_T30 | H830_T42 |
| Length | 1,560 mm | 1,560 mm |
| Width | 760 mm | 760 mm |
| Overall height | 735 mm | 830 mm |
| Top thickness | 30 mm | 42 mm |
| Leg height | 705 mm | 788 mm |
| Number of legs | 4 | 4 |

Each type had its own combination of materials and graphic properties.

### 5. Testing parametric behavior

We changed type parameters and measured the resulting geometry. The checks covered overall height, top thickness, individual leg heights, relative component positions, constraints and material assignments.

In a separate controlled test, we temporarily changed the dimensions and materials of the first type. After Revit regenerated the family, the second type retained its original parameters, dimensions and materials. We then rolled back the temporary changes.

### 6. Measuring the geometry

We inspected the solids, edges, faces and volumes of both types. We checked the material assigned to the tabletop and to each leg separately.

| Measure | A01 | A02 |
|---|---:|---:|
| Solids | 5 | 5 |
| Straight edges checked | 60 | 60 |
| Faces checked | 30 | 30 |
| Measured volume | 0.045720 m³ | 0.0611424 m³ |
| Specified dimensions matched | Yes | Yes |

### 7. Loading the family into a project

We created a separate Revit project, loaded the family and placed one instance of each type.

We checked that both types were available, the placed geometry matched the intended dimensions, the materials were assigned correctly and the 3D view showed the differences between the instances.

We also tested loading the saved family and placing each type temporarily in an existing project. Those placements were rolled back after inspection.

### 8. Creating and checking the schedule

The furniture schedule revealed a problem in the initial verification routine. It expected the schedule body to contain only item rows. An inspection of the actual Revit schedule showed a row of column headings and a blank row before the two furniture entries.

We updated the check to account for the actual row structure. A later trial identified both instances in the schedule and confirmed the family and type names.

The finding improved how the development tools verify Revit schedules.

### 9. Reopening the files

We saved and reopened the RFA and the test RVT. We confirmed that the family geometry, both types, their dimensions and materials, the instance positions and the schedule data had been preserved. Revit reported no warnings in the reopened test project.

We also reviewed the starting 3D view. In the first composition, the tables appeared small and nearly overlapped in projection. We revised the camera orientation and framing. On reopening the new example, both tables were fully visible without zooming, and all eight legs could be distinguished.

### 10. Results

| Measure | Result |
|---|---:|
| Parametric families in the final example | 1 |
| Family types | 2 |
| Placed instances | 2 |
| Components per instance | 5 |
| Edges checked across both types | 120 |
| Faces checked across both types | 60 |
| Parametric relationships | Verified |
| Type independence | Verified in the controlled test |
| Material assignments | Verified |
| Schedule | Created and checked |
| RFA and RVT reopened | Yes |
| Warnings in the final test project | 0 |

### 11. What the study established

ARA’s development tools created a parametric Revit family with multiple types, dimensional relationships and separate material assignments. The tests also covered placement, scheduling and reopening the saved files.

These results apply to the geometry and relationships tested. Preparing the example required local development tools.

#### Next steps for ARA

Further work will cover chairs, cabinets and other furniture, nested families, variable numbers of repeated components, adjustable profiles and complex surfaces. We also plan to connect geometry with product data, manage visibility and levels of detail, create product variants and populate manufacturer information.

Combining this work with the fireplace study will help us develop a workflow for building complex parametric BIM components from product documentation or a link to a selected item.

---

## Upcoming studies

### 04 · An architectural model from design documents

Create an editable BIM model from plans, elevations and sections. Compare the resulting model with the source drawings, check spatial relationships and assess how ARA identifies missing or contradictory information.

**Status · Partially tested**

### 05 · Automated production of construction documents

Prepare plans, elevations, sections, dimensions, annotations, schedules and sheets. Inspect the drawings, export a PDF set and repeat the checks after a design change.

**Status · Partially tested**

### 06 · Detailed timber framing

Model wall studs, floor framing, headers, rafters and related structural components. Study both reconstruction from the engineer’s documents and preparation of a preliminary framing scheme from the architectural design.

**Status · In development**

### 07 · Facade cladding and roof coverings with Dynamo

Model individual exterior finish components. Test layouts, cuts, corners, openings, junctions, quantities and updates when the host building changes.

**Status · In development**

### 08 · Reconstructing a BIM model from incomplete documents

Use plan images, selected elevations, photographs and additional information from public sources to reconstruct the spatial organization of a building.

Examine how ARA identifies contradictions, determines which information is missing and involves the architect in design decisions.

**Status · End-to-end trial planned**

### 09 · Automated BIM modeling from a point cloud

Reconstruct an existing building from laser scan data. Test recognition of architectural elements, creation of editable Revit objects and comparison of the resulting model with the original point cloud.

**Status · Planned for a later development phase**

---

## Testing methodology

We use a common approach to evaluate ARA. The exact checks depend on the assignment.

1. Define the task and acceptance criteria.
2. Prepare the source material.
3. Record the initial state of the project.
4. Perform the task with the software version under study.
5. Independently inspect actual geometry and parameters.
6. Identify errors and investigate their causes.
7. Correct the software where necessary.
8. Repeat the trial.
9. Check saved models after reopening them.
10. Document the results and remaining limitations.

For complex assignments, we also consider how independently the AI worked, how often the user had to intervene, how closely the model matched the source documents, the quality and editability of the result, consistency between the model and issued drawings, preservation of existing work and whether the method can be reused.

Where a reference model exists, we keep it separate from the source material used for modeling until the comparison stage. We retain the first result so it can be compared with subsequent corrections.

## Publication of study materials

The [Rumford 1500B sample family](https://github.com/archkirs/ara-revit/raw/refs/heads/main/samples/rumford-1500b/Renaissance%20Rumford%201500B.rfa) is available for independent review. We will add studies as new trials are completed. Future reports will distinguish modeling time from source preparation, revisions and verification.

Publication of material from real projects depends on confidentiality requirements and the right to share the source documents.

The studies reflect the software versions and conditions described in each case. Documentation for each public release will identify the capabilities available to users.

---

**ARCHKIRS Revit Agent** · [ARCHKIRS](https://archkirs.site) · [About the developer](https://archkirs.site/en/about) · [Web & AI](https://archkirs.site/en/web-ai)
