# Contributing to ARCHKIRS Revit Agent

ARA is in internal testing. This repository currently contains documentation, case studies and a sample Revit family. You can contribute without installing ARA.

## Share a Revit task

Check the [roadmap](ROADMAP.md) and [existing issues](https://github.com/archkirs/ara-revit/issues?q=is%3Aissue) first. Use the [feedback forms](SUPPORT.md) for questions, problems and workflow suggestions.

A useful example describes the starting model, the permitted action and a result another architect can verify.

> In a metric test project, two doors on Level 1 share mark D12. Find duplicate marks on this level and list both element IDs. Leave the marks, active view and model unchanged.

For a modeling task, include the units, dimensions and tolerance you would check. Explain which decisions need an architect’s approval. If you have tested a build, mention the Revit and ARA versions and distinguish a preview from an applied change.

## Improve a guide or sample

1. For a correction, link the page and identify the step or claim that needs work. For a new sample, describe the intended use in an issue before preparing files.
2. Make a focused change on a branch based on the latest `main`. Write public documentation in English and distinguish tested behavior from planned features.
3. Open a pull request with the reason for the change and what you checked. For a family, describe how you verified placement or dimensions in a test project. Say which checks are still pending.

## Protect project information

Use fictional data and only share material you have permission to publish. Review screenshots, title blocks, file paths, family parameters and embedded metadata for identifying information. Keep client models, drawings, credentials and raw logs private.

For a possible vulnerability, follow the [private reporting instructions](SECURITY.md).
