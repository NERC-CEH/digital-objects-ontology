[![Project Status: WIP – Initial development is in progress, but there has not yet been a stable, usable release suitable for the public.](https://www.repostatus.org/badges/latest/wip.svg)](https://www.repostatus.org/#wip)

# Digital Objects Ontology

Documentation: https://nerc-ceh.github.io/digital-objects-ontology/

## Scope

Rich metadata for diverse research outputs (articles, datasets, methods, etc.) including descriptions of the projects which allowed the creation of the outputs, the grants that funded the projects, the environmental monitoring facilities, programmes and networks that provided the data, the people and organisations who contributed to the projects and outputs, and their roles.

## Overview

Three modules from external ontologies: [FRAPO](https://sparontologies.github.io/frapo/current/frapo.html), [PRO](https://sparontologies.github.io/pro/current/pro.html) and [SCoRO](https://sparontologies.github.io/scoro/current/scoro.html).

Also heavily relies on [PROV-O](https://www.w3.org/TR/prov-o/) and [FOAF](http://xmlns.com/foaf/spec/).

Includes a handful of new predicates, for which the namespace https://digital.ceh.ac.uk/ontology/doo is used.

In the diagram below, classes that are coloured in are defined in more detail (i.e. the object properties and datatype properties that apply to them) elsewhere, either in the [Env-DCAT-AP](https://github.com/NERC-CEH/env-dcat-ap) or in the [Method Metadata Ontology](https://github.com/NERC-CEH/workflows-ontology/tree/main/method-metadata-ontology).

![Diagram of the Digital Objects Ontology](ontology/diagrams/digital_objects_ontology.svg)

Diagrams are made with [draw.io](https://www.drawio.com/) using [Chowlk Visual Notation](https://chowlk.linkeddata.es/notation.html), plus custom notation (see [legend](legend/legend.png)). The colour scheme is consistent across this repository, https://github.com/NERC-CEH/env-dcat-ap and https://github.com/NERC-CEH/workflows-ontology.

## Guidance on updating the Digital Objects Ontology

If you want to make changes to the Digital Objects Ontology, please follow the steps below:

1. Create an issue in this repository that describes your proposed change to the ontology
2. Create a new branch to work on the change
3. Make your change to the ontology in the [ontology/digital-objects-ontology.ttl](https://github.com/NERC-CEH/digital-objects-ontology/blob/main/ontology/digital-objects-ontology.ttl) file
4. In the ontology metadata at the top of the same file, update `dcterms:modified` to today's date, and update the ontology version number in `owl:versionIRI` and `owl:versionInfo` using [Semantic Versioning](https://semver.org/)
5. If you are not already listed as a contributor in the ontology metadata at the top of the same file, add a nested `dcterms:contributor` node to add at least your `sdo:name`, `sdo:affiliation` (preferably [ROR ID](https://ror.org/)) and `sdo:identifier` (preferably [ORCID](https://orcid.org/))
6. Update the diagram in the [ontology/diagrams/digital_objects_ontology.drawio](https://github.com/NERC-CEH/digital-objects-ontology/blob/main/ontology/diagrams/digital_objects_ontology.drawio) file to reflect the change you have made to the ontology
7. In the ontology metadata block to the left of the diagram, update `dcterms:modified` to today's date, add an URI to represent yourself as a `dcterms:contributor` (preferably [ORCID](https://orcid.org/)), update the ontology version number in `owl:versionIRI` and `owl:versionInfo`, and update `owl:priorVersion` accordingly
8. In the [codemeta.json](https://github.com/NERC-CEH/digital-objects-ontology/blob/main/codemeta.json) file, update `"dateModified"` to today's date, update the ontology version number in `"version"`
9. If you are not already listed as a contributor in the same file, add an entry to the `"contributor"` array containing at least your `"id"` (preferably [ORCID](https://orcid.org/)), `"familyName"`, `"givenName"`, `"type"` and `"affiliation"` with `"type"` and `"name"`
10. In the [CITATION.cff](https://github.com/NERC-CEH/digital-objects-ontology/blob/main/CITATION.cff) file, update the ontology version number in `version`
11. Use [WIDOCO](https://github.com/dgarijo/Widoco) to generate the updated ontology HTML documentation
    1.  If you do not have it already, download the latest stable JAR [release](https://github.com/dgarijo/Widoco/releases) of WIDOCO
    2.  Launch the JAR file by double-clicking on it
    3.  Select "Create template documentation from ontology file" and choose the digital-objects-ontology.ttl file
    4.  Note the default "Project export location" and then click "Next >"
    5.  Review the metadata appears correctly and then click "Next >"
    6.  Tick "Add all sections in a single document", tick "Publish provenance of the vocabulary" and then click "Generate! >"
    7.  Click "Validate ontology with OOPS!" and then click "Finish"
12. In the folder generated at the project export location (called "myDocumentation" by default), rename the "doc" folder as "docs"
13. Inside the "docs" folder, rename the "index-en.html" file as "index.html"
14. Move the "docs" folder to the root of the digital-objects-ontology folder to replace the existing one and delete the myDocumentation folder
15. Create a pull request to merge your branch to main, referencing your issue number
16. Once merged, GitHub Pages will automatically publish the updated documentation at https://nerc-ceh.github.io/digital-objects-ontology/