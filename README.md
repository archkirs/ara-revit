# ARA · ARCHKIRS Revit Agent

**One window moves. Which drawing still shows the old height?**

ARA is a Windows add-in in development for Autodesk Revit. We are building it to help architects use ChatGPT to review a model, make a change within a chosen scope and check the drawings that depend on it.

**Project preview · 1 January 2027**

**Alpha 1 target · 31 March 2027**

This repository introduces the project. The installer is still in development. This preview contains English documentation and fictional example data only.

## Start with a 100 mm change

An architect raises a window sill from 900 to 1,000 mm. The window stays 1,200 mm high. A section shows the new head height, but a typed note still quotes the old value. Which one would you issue?

[Check the worked example](WALKTHROUGH.md#window) · [Explore three model checks](WALKTHROUGH.md) · [See the development roadmap](ROADMAP.md)

## What we are testing

- **Model review.** Find missing information, compare selections and check quantities.
- **Architecture.** Create and edit elements and families. Keep supporting construction and finishes independently editable.
- **Documentation.** Check dimensions, tags, schedules, sheet layout and PDF output.
- **Automation.** Test repeatable Dynamo layouts and changes to the geometry underneath them.

Our development builds have exercised individual modeling and drawing operations in Revit. We are testing which workflows can be repeated from a clean installation. Alpha 1 will include the functions that pass those checks. The release notes will list supported versions, accounts, access modes and limitations.

## Who controls the model?

The architect chooses the project and grants access. We are testing three modes. **Read Only** is for inspection. **Review** lets you inspect supported changes before applying them. **Autonomous** is for work you explicitly authorize within a defined scope.

Revit operations run on the workstation. A connected AI service may receive information needed for a request. Please keep project files, screenshots, credentials and client details out of public discussions.

## Follow the project

Star this repository to find it again. We will share the supported workflows and installation instructions here when the first alpha is ready.

ARA is an independent project by ARCHKIRS.
