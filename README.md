![ARCHKIRS Revit Agent (ARA)](assets/ara-banner.png)

# AI for architectural design in Autodesk Revit

ARCHKIRS Revit Agent (ARA) is a professional add-in for architectural design, building information modeling (BIM) and construction documentation in Autodesk Revit.

Describe the task in everyday language, confirm the design decisions and continue working in Revit. ARA connects large language models (LLMs) to Revit so architects can spend less time transferring information from drawings and catalogs into the model.

We are developing and testing ARA with ChatGPT. The architecture also allows us to add support for Claude, Gemini, Grok and locally hosted language models.

**Internal testing · ChatGPT and Revit 2026.4**  
The public Alpha 1 installer is still in development. To hear when a release is published, choose **Watch → Custom → Releases** on GitHub.

[Explore the sample Revit family](samples/rumford-1500b/README.md) · [Questions and feedback](SUPPORT.md) · [Contribute](CONTRIBUTING.md) · [Report a security concern](SECURITY.md)

[Roadmap](ROADMAP.md) · [Case studies](CASE-STUDIES.md) · [ARCHKIRS](https://archkirs.site) · [ARA on the ARCHKIRS website](https://archkirs.site/en/web-ai/archkirs-revit-agent)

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

How much work can an architect hand over in a single session? These studies show the time spent on modeling and what the architect could use afterward.

| Assignment | Modeling time | Result |
|---|---:|---|
| [Structural framing from three PDFs](CASE-STUDIES.md#structural-framing) | **2–3 hours** | 382 framing elements in the coordination selection, using an earlier ARCHKIRS Revit MCP implementation. |
| [From a product name to a fireplace family](CASE-STUDIES.md#fireplace) | **About 13 minutes** | First editable RFA saved with the experimental ARA Family Authoring module. |

The architect estimated the time spent modeling the framing. The fireplace interval was logged from the empty Family Editor to the first save. Source research, later revisions and independent checks took additional time.

**Try the result in Revit** · [Download the Renaissance Rumford 1500B fireplace family (.rfa)](https://github.com/archkirs/ara-revit/raw/refs/heads/main/samples/rumford-1500b/Renaissance%20Rumford%201500B.rfa) · [Sample notes](samples/rumford-1500b/README.md)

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
| Operating system | Windows x64 |
| Revit version | Autodesk Revit 2026.4 |
| First AI integration | ChatGPT |
| Interface and documentation | English |

## Open source and distribution

We plan to distribute ARA free of charge through GitHub and release our own code under the [Mozilla Public License 2.0](https://www.mozilla.org/en-US/MPL/2.0/).

Users will be able to run ARA without a separate ARCHKIRS subscription. Autodesk Revit and the selected AI service remain subject to their providers’ terms.

---

**ARCHKIRS** · [Website](https://archkirs.site) · [About](https://archkirs.site/en/about) · [Web & AI](https://archkirs.site/en/web-ai)
