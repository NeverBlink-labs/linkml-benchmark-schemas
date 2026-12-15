# SHACL shapes

A collection of real-world SHACL shapes graphs under open licenses, used to test converting SHACL to LinkML. The files are taken as published and converted to gzip-compressed N-Triples, without other changes to their content. Each folder holds one data file, `main.nt.gz`. See the README in each folder for the source, license and download details.

| Folder | Shapes | Domain | Node shapes | `sh:path` | Triples | License |
|---|---|---|---:|---:|---:|---|
| `dcat-ap-3` | DCAT-AP 3.0.1 (SEMIC) | data catalogs | 17 | 130 | 666 | CC BY 4.0 |
| `dcat-ap-hvd` | DCAT-AP for High Value Datasets 3.0.0 (SEMIC) | data catalogs | 16 | 75 | 514 | CC BY 4.0 |
| `geodcat-ap-3` | GeoDCAT-AP 3.1.0 (SEMIC) | geospatial data catalogs | 51 | 654 | 4,128 | CC BY 4.0 |
| `mobilitydcat-ap` | mobilityDCAT-AP 3.0.0 | mobility data catalogs | 15 | 74 | 1,152 | CC BY 4.0 |
| `qudt` | QUDT schema 3.5.5, without OWL | units and quantities | 68 | 191 | 2,235 | CC BY 4.0 |
| `shacl-shacl` | SHACL for SHACL (W3C) | SHACL itself | 12 | 61 | 424 | W3C Software and Document License |
| `brick` | Brick Schema 1.5.0, OWL with SHACL | buildings | 1,786 | 522 | 62,579 | BSD-3-Clause |

They are written in different ways:

- DCAT-AP 3.0.1 uses blank property shapes with `sh:severity`. The others from SEMIC, HVD and GeoDCAT-AP, name their property shapes.
- mobilityDCAT-AP names its property shapes too, and adds `sh:message`, `sh:severity` and `sh:languageIn` to them.
- QUDT has no `sh:targetClass`: its classes are also its node shapes (implicit class targets), with `rdfs:subClassOf` between them.
- SHACL for SHACL uses `sh:or`, `sh:xone`, `sh:not`, `sh:hasValue` and paths that are not one property.
- Brick puts OWL classes, `rdfs:subClassOf` and SHACL shapes in one graph, with SHACL rules (`sh:rule`), SPARQL constraints and custom targets (`sh:target`).
