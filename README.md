<h1 align="center">Altova Schemaagent 2026 - XML Schema Relationship Analysis on Windows 10/11</h1>

<p align="center"><i>Altova Schemaagent 2026 is a visual analysis environment for XML schemas and the files that depend on them. It draws the relationships between XSD, XSLT, and MapForce mappings so architects can see how a data model fits together before changing it. It is used by integration teams, data architects, and developers who maintain large schema repositories.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Altova Schemaagent 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://mohanpratama72.github.io/altova-schemaagent-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Altova Schemaagent 2026

Altova Schemaagent 2026 is a schema relationship analysis tool from Altova, the software company behind XMLSpy and MapForce. Unlike a plain XML editor, which shows you one file at a time, it works at the level of the whole repository and renders the imports, includes, and references between schemas as a navigable graph. You point it at a folder or a project, and it discovers how the files relate to each other.

The program was built for the everyday situation in enterprise data modeling where an XSD is imported by a dozen other schemas, extended by XSLT stylesheets, and consumed by MapForce mappings. Schemaagent reads those XSD, XSLT, and mapping files on a Windows machine and shows the dependency chain visually, so you can spot an orphaned schema, a broken import, or a stylesheet that would break before you touch anything. It sits alongside editors like XMLSpy and design tools like MapForce and shares their file formats.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1.6 GHz dual-core | 2.4 GHz quad-core or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Display at 1280x800 | Display at 1920x1080 or higher |
| Storage | 200 MB free space | 1 GB free space on an SSD |
| Schema repository | Local folder with a few XSD files | Project folder with linked XSD, XSLT, and MapForce files |

## What It Does

* Discovers every XSD, XSLT, and MapForce mapping file under a chosen folder and indexes how they reference each other.
* Draws the import, include, and reference relationships as a visual graph you can pan, zoom, and rearrange.
* Highlights dependencies for a selected schema so you can see what it imports and what imports it.
* Compares two versions of a schema and lists the elements, attributes, and type definitions that changed.
* Follows a chain from an XSD through to the XSLT stylesheets and MapForce mappings that consume it.
* Opens any node in the graph directly in XMLSpy or MapForce when those tools are installed.

## Why It's Useful

The hardest part of maintaining a schema repository is not editing one file, it is knowing what else will break when you do. A single change to a shared type definition can ripple into stylesheets and mappings that nobody on the team remembers. Schemaagent makes that ripple visible before you save, by showing the full set of files that depend on the one you are editing.

It also saves time on the slow work of orientation. When you inherit a project with hundreds of XSD and XSLT files, opening them one by one and tracing imports by hand can take hours. Loading the folder into Schemaagent gives you the map in seconds, so you can answer "where is this type used?" without guessing.

Finally, it removes a class of quiet failures. A schema that is no longer imported by anything, or a stylesheet pointing at a path that has moved, is easy to miss in a text editor. The dependency graph surfaces those orphans and broken links so they get cleaned up instead of lingering in the repository.

## Getting Started

1. Run the installer and complete setup, then launch Schemaagent 2026 from the Start menu.
2. Choose File > Open Project and select the folder that holds your XSD, XSLT, and MapForce files.
3. Let the tool scan the folder and build its index of relationships, then confirm the graph view appears.
4. Click a schema node to select it and inspect its incoming and outgoing references in the side panel.
5. Open a dependent file from the graph to confirm the link resolves correctly, which validates the index.

## Common Tasks

**Trace what imports a shared schema.** Open your project, select the common schema in the graph, and look at the incoming reference list. Every importing file is listed there, so you can open each one before changing a type.

**Compare a revised schema to the previous version.** Use the comparison command on the two XSD files and review the element and attribute differences it reports. The changed definitions are grouped so you can decide whether dependents need updating.

**Find orphaned or broken schemas.** Scan the full graph and look for nodes with no connections or links shown as unresolved. These are candidates for removal or path fixes, and the graph makes them obvious at a glance.

**Jump from a schema to its MapForce mapping.** Select the XSD node and open the mapping that references it directly from the graph. This saves hunting through folders for the mapping that consumes a given type.

## FAQ

### Can Schemaagent analyze files that live on a network share?
Yes, you can point a project at a mapped network drive, though scanning large remote folders is slower than local storage. Copying the repository to a local SSD first gives a faster first index.

### Does it edit the XSD or XSLT files themselves?
Schemaagent is an analysis and visualization tool, not an editor. It opens files for inspection and jumps to XMLSpy or MapForce for actual changes, keeping your editing in the tools built for it.

### How does it handle MapForce mappings in the graph?
It reads .mfd mapping files and shows them as nodes linked to the schemas they consume. That lets you see the mapping layer alongside the schema layer in one view.

### Can I analyze a repository without owning XMLSpy or MapForce?
Yes, the graph and comparison features work on their own. The open-in-editor shortcuts only activate when the companion Altova tools are installed on the same machine.

## Notes

Altova and Schemaagent are trademarks of Altova GmbH. Windows is a trademark of Microsoft Corporation. This page describes Schemaagent 2026 and is not affiliated with or endorsed by Altova.