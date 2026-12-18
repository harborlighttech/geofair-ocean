---
layout: vocab
title: Digital object type
vocab: object_type
main_class: page-prose
permalink: /vocab/object-type/
---
Ids follow the [DataCite Metadata Schema 4.7 `resourceTypeGeneral`](https://datacite-metadata-schema.readthedocs.io/en/4.7/appendices/appendix-1/resourceTypeGeneral/) controlled list. Each term records its [COAR Resource Types 3.2](https://vocabularies.coar-repositories.org/resource_types/) concept URI where one exists (marked *broad* or *close* when the match is not exact) and the DCMI Type class that DataCite suggests as the Dublin Core mapping. A resource's object types are emitted in its JSON-LD as `schema:additionalType`: the COAR URI when present, otherwise the DCMI URI, otherwise the DataCite value as text.

Each term is also mapped to the [NERC Vocabulary Server collection N06](https://vocab.nerc.ac.uk/collection/N06/current/) (*NERC Environmental Data Centres DataCite General Resource Types*, 15 concepts from the DataCite 4.0 list, maintained by BODC). The 15 DataCite values N06 covers are exact matches and appear in the term's `sameAs`; 15 newer DataCite values are *broad* matches to the N06 concept they specialise (publication genres to Text, computational notebook to Software, instrument to PhysicalObject) and appear as `broadMatch`. Award, Poster, Presentation and Project have no N06 counterpart.
