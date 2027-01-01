# ARCHKIRS Revit Agent

**AI for architectural design in Autodesk Revit**

ARCHKIRS Revit Agent (ARA) is a professional add-in for architectural design, building information modeling (BIM) and construction documentation in Autodesk Revit.

ARA connects large language models (LLMs) to Revit so architects can describe what they want to design or change in everyday language.

We are developing and testing ARA with ChatGPT. The architecture also allows us to add support for Claude, Gemini, Grok and locally hosted language models.

**In active development · Target date for Alpha 1 — March 31, 2027**

[Roadmap](ROADMAP.md) · [Case studies](CASE-STUDIES.md) · [ARCHKIRS](https://archkirs.site)

## The idea behind ARA

Our goal is to support architects throughout a building project, from reviewing source documents and creating the model to issuing construction drawings and coordinating revisions across disciplines.

The architect sets the design intent, develops the layout and chooses structural systems, materials and construction methods. ARA analyzes the task, plans the work, selects the appropriate Revit tools, models the elements and checks the result.

We pay particular attention to how the building will be constructed, how easily the model can be edited and how reliably other members of the design team can use it.

## From source documents to a BIM model

A project may start with a written brief, sketches, photographs, plans, elevations, sections, PDF drawings, product catalogs or an existing BIM model.

One of our main goals is to build an editable Revit model even when the available drawings are incomplete. We are developing ARA to reconcile information across documents, look up missing technical data in public sources when web access is available, flag discrepancies and ask the architect to resolve decisions that affect the design.

## Core capabilities in development

| Area | Scope |
|---|---|
| Architectural modeling | Create and edit building elements and their relationships in Revit. |
| Structural modeling | Model structural components from the engineer’s drawings. |
| Family Editor | Create parametric families from drawings, images and product documentation. |
| Dynamo integration | Use computational design to model complex assemblies and individual finish components. |
| Construction documentation | Prepare drawings, dimensions, schedules and sheets, then issue PDFs. |
| BIM analysis | Check geometry, parameters and the impact of design changes. |
| Coordination | Compare architectural, structural and building services models. |

Longer-term plans include building services design, site and landscape modeling, office BIM standards and **Scan to BIM**, the automated creation of editable models of existing buildings from point clouds.

[Explore current capabilities, planned features and release milestones →](ROADMAP.md)

## Case studies

### Structural framing from PDF drawings

Using the structural engineer’s drawings, we modeled beams, joists, rafters and headers in a working copy of an existing architectural model. The study covered **382 framing elements**. It revealed a beam projecting beyond an exterior wall and produced drawings for review with the engineer.

The study used an earlier ARCHKIRS Revit MCP implementation. Its methods inform the development of ARA.

[Read the structural coordination study →](CASE-STUDIES.md#structural-framing)

### A fireplace family from a manufacturer’s drawing

We used the experimental ARA Family Authoring module to model a Renaissance Rumford 1500B fireplace directly in the Revit Family Editor.

The resulting fixed-size RFA contains **292 native Revit solids and 11 materials**. A dimensional check led to a correction of eight profiles while preserving the other 284 solids.

[Read the fireplace study →](CASE-STUDIES.md#fireplace) · [Browse all case studies →](CASE-STUDIES.md)

## How ARA works

ARA runs on the architect’s computer and communicates with Autodesk Revit through its own local software module.

The connected language model interprets the request, analyzes the information available to it and plans the work. ARA’s local tools perform operations in Revit and check the results.

The architect chooses which projects ARA can access and how independently it can work, from read-only analysis to carrying out an authorized task. Depending on the connection, the AI service may receive project information needed to process the request.

## About the developer

ARA is being developed by a practicing architect with more than 20 years of professional experience in architectural design and construction.

The project draws on experience designing buildings, producing construction documents, coordinating with engineers and seeing projects through construction.

[About the developer →](https://archkirs.site/en/about)

## Project status

ARA is undergoing internal trials. We are bringing the tools together in a single installable product. The public installer is still in development.

| First public release | Planned configuration |
|---|---|
| Version | Alpha 1 |
| Target date | March 31, 2027 |
| Operating system | Windows x64 |
| Revit version | Autodesk Revit 2026.4 |
| First AI integration | ChatGPT |
| Interface and documentation | English |

## Open source and distribution

We plan to distribute ARA free of charge through GitHub and release our own code under the [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/).

Users will be able to run ARA without a separate ARCHKIRS subscription. Autodesk Revit and the selected AI service remain subject to their providers’ terms.

---

**ARCHKIRS** · [Website](https://archkirs.site) · [About](https://archkirs.site/en/about) · [Web & AI](https://archkirs.site/en/web-ai)
