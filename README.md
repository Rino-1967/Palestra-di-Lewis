# Palestra di Lewis

A browser-based exercise tool for general chemistry students to practise drawing Lewis structures. The user interface is in Italian.

## What it does

- Students pick elements from the periodic table and draw atoms, bonds, lone pairs, unpaired electrons and formal charges.
- The program checks composition, connectivity, valence-electron count, electrons around each atom and formal charges, and returns a hint.
- Where a geometry question is defined, a VSEPR question follows a correct structure.
- 50 exercises in four levels: simple molecules (15), ions and formal charges (12), oxoacids and ionic compounds (13), octet exceptions (10).

## Conventions and limitations

- For species such as H2SO4, H3PO4 and H2SO3, both the expanded-octet and the charge-separated forms are accepted.
- For resonance hybrids, any one valid contributing structure is accepted.
- BeCl2 and BF3 are accepted only in the incomplete-octet form.
- Drawings are two-dimensional: molecular geometry is tested by question, not by drawing.
- No data are collected or stored.

## Use

Publish the files with GitHub Pages (or any HTTPS server). Students can add the page to their home screen; after the first visit it also works offline. There are no dependencies and no build step. `index.html` can also be opened directly in a desktop browser.

## Editing the exercises

Exercises are listed in the `EXERCISES` array inside `index.html`.

## Author and licence

Prof. Pellegrino Conte, University of Palermo. Developed with the assistance of Claude (Anthropic). Copyright 2026 Pellegrino Conte.

Released under the [PolyForm Noncommercial License 1.0.0](LICENSE): use, modification and redistribution are allowed for noncommercial purposes only. Commercial use requires written permission from the author.
