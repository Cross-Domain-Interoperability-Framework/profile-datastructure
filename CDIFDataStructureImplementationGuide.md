# CDIF Data Structure Profile — Implementation Guide

The **CDIF Data Structure profile** (`cdifDataStructure`) documents the *organisation of values inside a dataset* — how variables play roles in a data structure (dimension, measure, identifier, attribute), how the variables are keyed (primary and foreign keys), and which physical data layout is in use (wide, long, dimensional). It builds on the CDIF Data Description profile (which describes the variables themselves) and adds the structural relationships among them. There are two typical applications of the profile 1.)to represent a data structure as a reusable object that can be referenced from multiple dataset descriptions; and 2.) to represent the data structure of a distribution inline in a dataset description.



This guide documents the profile-specific constraints. The **CDIF Data Structure profile** is combined with core, discovery and data description profiles in a separate document specification **doc-discoverydatadescriptionstructure**. Have a look at that repository to see complete dataset examples.



See also [graphical presentation of the Data Structure profile model](https://cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/cdif-uml-model/CDIFDataStructure/index.html).



# Table of contents

* [1. Purpose and scope](#1-purpose-and-scope)
* [2. Conformance](#2-conformance)
* [Properties added to schema:DataDownload in schema:Dataset](#properties-added-to-schemadatadownload-in-schemadataset)

  * [cdif:isStructuredBy](#cdifisstructuredby)
* [Classes](#classes)

  * [cdi:DataStructure and subtypes.](#cdidatastructure-and-subtypes)
  * [cdi:DimensionalDataStructure](#cdidimensionaldatastructure)
  * [cdi:LongDataStructure](#cdilongdatastructure)
  * [cdi:WideDataStructure](#cdiwidedatastructure)
  * [cdi:DataStructureComponent (abstract)](#cdidatastructurecomponent-abstract)
  * [cdi:AttributeComponent](#cdiattributecomponent)
  * [cdi:DimensionComponent](#cdidimensioncomponent)
  * [cdi:IdentifierComponent](#cdiidentifiercomponent)
  * [cdi:MeasureComponent](#cdimeasurecomponent)
  * [cdi:VariableDescriptorComponent](#cdivariabledescriptorcomponent)
  * [cdi:VariableValueComponent](#cdivariablevaluecomponent)
  * [cdif:PrimaryKey](#cdifprimarykey)
  * [cdif:ForeignKey](#cdifforeignkey)
  * [cdi:RepresentedVariable](#cdirepresentedvariable)
* [Value types](#value-types)

  * [Object reference](#object-reference)
  * [schema:Identifier](#schemaidentifier)
  * [cdifConceptOrTerm](#cdifconceptorterm)
* [Classes referenced from other CDIF profiles](#classes-referenced-from-other-cdif-profiles)

  * [dcat:CatalogRecord](#dcatcatalogrecord)
  * [schema:DataDownload](#schemadatadownload)
  * [schema:DefinedTerm](#schemadefinedterm)
  * [cdi:UnitType](#cdiunittype)
  * [cdif:DescriptorVariable](#cdifdescriptorvariable)
  * [cdif:DescriptorValueDomain](#cdifdescriptorvaluedomain)
  * [cdif:SubstantiveValueDomain](#cdifsubstantivevaluedomain)
  * [cdif:SentinelValueDomain](#cdifsentinelvaluedomain)
  * [cdif:EnumerationDomain](#cdifenumerationdomain)
  * [CdifCodelistConcept](#cdifcodelistconcept)
  * [cdi:ValueAndConceptDescription](#cdivalueandconceptdescription)
* [Validation](#validation)
* [Provenance of the artefacts](#provenance-of-the-artefacts)

## 1. Purpose and scope

[^ Back to TOC](#table-of-contents)

A CDIF Data Description record (the parent profile) describes *what variables* a dataset measures and *how they map to physical positions in the file*. The Data Structure profile adds another layer: *what roles those variables play in the structure of the dataset and how records are keyed*. A schema:DataDownload distribution gains a `cdif:isStructuredBy` link that points to one of three concrete structure types — `cdi:WideDataStructure`, `cdi:LongDataStructure`, or `cdi:DimensionalDataStructure` (subtypes of the abstract `cdi:DataStructure`) — each of which lists data-structure components (identifier, measure, attribute, dimension, variable-descriptor, variable-value). Components are typed by their role and bind to a `cdi:RepresentedVariable` (a logical variable, independent of physical layout). Primary and foreign keys reference ordered sets of represented variables.



## 2. Conformance

[^ Back to TOC](#table-of-contents)



### Dataset description



An instance dataset description that includes this profile must declare conformance:

```json
"schema:subjectOf": {
  "@id": "https://example.org/metadata/record-1",
  "@type": ["schema:Dataset"],
  "schema:additionalType": [{"@id": "dcat:CatalogRecord"}],
  "schema:about": {"@id": "https://example.org/dataset/1"},
  "dcterms:conformsTo": [
    {"@id": "https://w3id.org/cdif/core/2.0"},
    {"@id": "https://w3id.org/cdif/data_structure/2.0"}
  ]
}
```

A record conforming to several profiles lists every profile IRI in `dcterms:conformsTo`. A record that uses this module through the DiscoveryDataDescriptionStructure composite must also declare `https://w3id.org/cdif/core/2.0` and `https://w3id.org/cdif/discovery/2.0`, and `https://w3id.org/cdif/data_description/2.0` when its `schema:variableMeasured` is non-empty.

The record must also include at least one `schema:distribution` of type `schema:DataDownload` whose `cdif:isStructuredBy` value is either an inline instance of one of "cdi:DimensionalDataStructure", "cdi:LongDataStructure", or "cdi:WideDataStructure", or an object reference to a web-accessible instance of one of these objects. At least one such download is required, not every one: a record may also distribute documentation, a checksum file or a landing page, none of which have a structure to declare.

Three placements satisfy this, and any one of them is enough:

- **On the download** — the ordinary case, where the distribution is the data.
- **On a WebAPI action result** — a `schema:WebAPI` carries no data itself; the thing that does is the `schema:result` of its `schema:potentialAction`, which is typed `schema:DataDownload`.
- **On the parts of a bundle** — a distribution holding several datasets asserts the structure on each `schema:hasPart`, not on the container, since one structure over the whole archive would say something of the file that is true of only some of its members. Where several parts share a layout, state it inline on one and carry an `@id` reference to that node on the others. Note that the parts are defined by the **manifest** profile (`schema:MediaObject`, deliberately not `schema:DataDownload` — they are not independently retrievable). A record whose distribution carries `schema:hasPart` **must** therefore also declare conformance to `https://w3id.org/cdif/manifest/2.0`, and the schema enforces this: without the manifest profile nothing validates the parts themselves, so a structure could be asserted on a part that no rule has checked. The requirement is triggered by the presence of `schema:hasPart` on any distribution, not by where the structure happens to be attached.

### Standalone DataStructure

A standalone DataStructure Object is a JSON-LD document that has a root @type that is one of "cdi:DimensionalDataStructure", "cdi:LongDataStructure", or "cdi:WideDataStructure".  This document can be referenced for use in other metadata records using its @id identifier, which must dereference on the web to GET the DataStructure object.

### Other Properties

Other properties in this profile are optional; conformance requires only that the constraints expressed in `cdifDataStructureStructuredSchema.json` and `dataStructureRules.shacl` are satisfied. The schema is open-world: properties not described by the profile are allowed.



# Properties added to schema:DataDownload in schema:Dataset

[^ Back to TOC](#table-of-contents)

Data Structure profile adds one property to each `schema:DataDownload` distribution item that is included in a Dataset description record. Standalone data structure description instances carry no `schema:distribution` at all: the structure is the subject of the record, not something attached to downloadable data, and a distribution there would describe a different resource than the one the record is about.

|property|cardinality|content|
|-|-|-|
|`cdif:isStructuredBy`|**Required** on at least one DataDownload, repeatable|inline `cdi:DimensionalDataStructure`, `cdi:LongDataStructure` or `cdi:WideDataStructure`, or an `@id` reference; or an array of these|

### cdif:isStructuredBy

* **Cardinality:** Required, for at least one conforming DataDownload in a Dataset document instance. The DataDownload might be a direct child of `schema:distribution`, the `schema:result` of a WebAPI action, or a `schema:hasPart` member of a bundle distribution. Repeatable: a single file holding more than one dataset -- a NeXus file with both a dimensional view and the raw wide table -- carries an array of structures, and neither is "the" structure of the file.
* **Content:** one of: an inline `cdi:DimensionalDataStructure`, `cdi:LongDataStructure`, or `cdi:WideDataStructure`; or an `@id` reference to a DataStructure object defined elsewhere (but accessible on the web); or an array of either.
* **Description:** Links a distribution to the data structure that organises its records.

# Classes

[^ Back to TOC](#table-of-contents)

The profile defines the data structure classes, the role-typed components that make up a structure, the two key classes, and the represented variable that a component binds to. `cdi:DataStructure` and `cdi:DataStructureComponent` are abstract: a record never states either type, only one of their subtypes.

|class|`@type` token|role|
|-|-|-|
|[cdi:DataStructure](#cdidatastructure-and-subtypes)|none (abstract)|Common properties of the three layouts below.|
|[cdi:DimensionalDataStructure](#cdidimensionaldatastructure)|`cdi:DimensionalDataStructure`|Structure of a multidimensional ("cube") dataset.|
|[cdi:DimensionGroup](#cdidimensiongroup)|`cdi:DimensionGroup`|A reusable set of dimensions. A value of `cdif:usesDimensionGroup`.|
|[cdi:LongDataStructure](#cdilongdatastructure)|`cdi:LongDataStructure`|Structure of a long ("entity-attribute-value") dataset.|
|[cdi:WideDataStructure](#cdiwidedatastructure)|`cdi:WideDataStructure`|Structure of a wide (one-row-per-unit) dataset.|
|[cdi:DataStructureComponent](#cdidatastructurecomponent-abstract)|none (abstract)|Base of the role-typed components; each binds a variable to a role in the structure.|
|[cdi:AttributeComponent](#cdiattributecomponent)|`cdi:AttributeComponent`|Qualifies observations or gives supplementary information. All three layouts.|
|[cdi:DimensionComponent](#cdidimensioncomponent)|`cdi:DimensionComponent`|A coordinate axis. Dimensional layout only.|
|[cdi:IdentifierComponent](#cdiidentifiercomponent)|`cdi:IdentifierComponent`|Identifies the unit a record is about. Wide and Long layouts.|
|[cdi:MeasureComponent](#cdimeasurecomponent)|`cdi:MeasureComponent`|Holds the observed or derived values. Dimensional and Wide layouts.|
|[cdi:VariableDescriptorComponent](#cdivariabledescriptorcomponent)|`cdi:VariableDescriptorComponent`|Says which variable a row records. Long layout only.|
|[cdi:VariableValueComponent](#cdivariablevaluecomponent)|`cdi:VariableValueComponent`|Carries the value of that variable. Long layout only.|
|[cdif:PrimaryKey](#cdifprimarykey)|`cdif:PrimaryKey`|Ordered set of variables that uniquely identify a record. The value of `cdif:hasPrimaryKey`.|
|[cdif:ForeignKey](#cdifforeignkey)|`cdif:ForeignKey`|Variables whose values match a key in another dataset. The value of `cdif:hasForeignKey`.|
|[cdi:RepresentedVariable](#cdirepresentedvariable)|`cdi:RepresentedVariable`|The logical variable a component binds to.|

Values that are structures rather than classes in their own right — object references, `schema:Identifier` and the `cdifConceptOrTerm` union — are described under [Value types](#value-types). Classes this profile uses whose authoritative definitions live in other profiles are under [Classes referenced from other CDIF profiles](#classes-referenced-from-other-cdif-profiles).

## cdi:DataStructure and subtypes.

[^ Back to TOC](#table-of-contents)

Abstract base for `cdi:DimensionalDataStructure`, `cdi:LongDataStructure`, and `cdi:WideDataStructure`. Instances must be typed as one of those subtypes; `cdi:DataStructure` itself may not appear in a record's `@type`, alone or beside a subtype. It carries the common properties listed below; the subtypes constrain which `DataStructureComponent` kinds may appear in `cdif:hasDataStructureComponent`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string; one of `cdi:DimensionalDataStructure`, `cdi:LongDataStructure`, `cdi:WideDataStructure`|
|`cdif:hasDataStructureComponent`|**Required**, repeatable (≥1)|array of `cdi:DataStructureComponent` subtype instances or `@id` references|
|`@id`|Optional|string|
|`cdif:hasPrimaryKey`|Optional|inline `cdif:PrimaryKey` or `@id` reference|
|`cdif:hasForeignKey`|Optional, repeatable|array of inline `cdif:ForeignKey` or `@id` references|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string. Concrete value is one of `cdi:DimensionalDataStructure`, `cdi:LongDataStructure`, `cdi:WideDataStructure`.

### @id

* **Cardinality:** Optional
* **Content:** string
* **Description:** Identifier for this DataStructure node, useful when the structure is referenced from multiple distributions.

### cdif:hasDataStructureComponent

* **Cardinality:** Required, Repeatable (≥1)
* **Content:** array of `cdi:DataStructureComponent` subtype instances or `@id` references.
* **Description:** The components that make up the data structure. The valid component subtypes depend on the concrete DataStructure subtype — see each subtype below.

### cdif:hasPrimaryKey

* **Cardinality:** Optional
* **Content:** inline `cdif:PrimaryKey` or `@id` reference.
* **Description:** Variables in the structure that uniquely identify a record.

### cdif:hasForeignKey

* **Cardinality:** Optional, Repeatable
* **Content:** array of inline `cdif:ForeignKey` or `@id` references.
* **Description:** Variables whose values identify records in a different dataset.



## cdi:DimensionalDataStructure

[^ Back to TOC](#table-of-contents)

Structure of a multidimensional ("cube") dataset, described by dimension, measure and attribute components. Subtype of `cdi:DataStructure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:DimensionalDataStructure`|
|`cdif:hasDataStructureComponent`|**Required**, repeatable (≥1)|array of `cdi:DimensionComponent`, `cdi:MeasureComponent`, `cdi:AttributeComponent` or `@id` references; at least one dimension component|
|`cdif:usesDimensionGroup`|Optional, Repeatable|array of [cdi:DimensionGroup](#cdidimensiongroup) or `@id` references|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:DimensionalDataStructure`.

### cdif:hasDataStructureComponent

* **Cardinality:** Required, Repeatable (≥1)
* **Content:** array; each item is one of `cdi:DimensionComponent`, `cdi:MeasureComponent`, `cdi:AttributeComponent`. At least one item must be a `cdi:DimensionComponent`; a structure of measures only is not a dimensional structure. An `@id` reference also satisfies the schema, which cannot see what a reference points to, so it should point to a dimension component.
* **Description:** a list of data structure component object that associate variable with their roles in the data structure

### cdif:usesDimensionGroup

* **Cardinality:** Optional, Repeatable
* **Content:** array of [cdi:DimensionGroup](#cdidimensiongroup) or `@id` references
* **Description:** groups of dimensions that this structure uses, inline or by reference.

## cdi:DimensionGroup

[^ Back to TOC](#table-of-contents)

A named set of dimensions that can be reused across dimensional structures. Its dimension components are also components of each structure that uses it, and the structure still lists its own components in `cdif:hasDataStructureComponent`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|array of strings, contains `cdi:DimensionGroup`|
|`cdif:hasDimensionComponent`|**Required**, Repeatable|array of cdi:DimensionComponent or `@id` references, at least one|
|`@id`|Optional|string|
|`schema:identifier`|Optional|identifier of the group, as for other classes|
|`schema:name`|Optional|string|

### cdif:hasDimensionComponent

* **Cardinality:** Required, Repeatable
* **Content:** array of cdi:DimensionComponent or `@id` references, at least one
* **Description:** the dimension components in this group, inline or by reference.

## cdi:LongDataStructure

[^ Back to TOC](#table-of-contents)

Structure of a long ("entity-attribute-value") dataset, described by identifier, measure, attribute, variable-descriptor and variable-value components. Subtype of `cdi:DataStructure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:LongDataStructure`|
|`cdif:hasDataStructureComponent`|**Required**, repeatable (≥3)|array of `cdi:IdentifierComponent`, `cdi:VariableDescriptorComponent`, `cdi:VariableValueComponent` (exactly one each, inline) and `cdi:AttributeComponent`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:LongDataStructure`.

### cdif:hasDataStructureComponent

* **Cardinality:** Required, Repeatable (≥3): exactly one `cdi:IdentifierComponent`, exactly one `cdi:VariableDescriptorComponent` and exactly one `cdi:VariableValueComponent`, plus zero or more `cdi:AttributeComponent`.
* **Content:** array; each item is one of `cdi:IdentifierComponent`, `cdi:VariableDescriptorComponent`, `cdi:VariableValueComponent`, `cdi:AttributeComponent`. The three required components must be given inline: the schema recognises a component by its `@type`, which an `@id` reference does not carry, so a reference cannot count as one of them. Attribute components may be given inline or as `@id` references. (The Wide and Dimensional layouts accept references for any component.)
* **Description:** a list of data structure component object that associate variable with their roles in the data structure

( cdi:LongDataStructure inherits `cdif:hasPrimaryKey` and `cdif:hasForeignKey` from `cdi:DataStructure`.)

## cdi:WideDataStructure

[^ Back to TOC](#table-of-contents)

Structure of a wide (one-row-per-unit) dataset, described by identifier, measure and attribute components. Each record represents properties of one unit in the population. Subtype of `cdi:DataStructure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:WideDataStructure`|
|`cdif:hasDataStructureComponent`|**Required**, repeatable (≥1)|array; each item is one of `cdi:IdentifierComponent`, `cdi:MeasureComponent`, `cdi:AttributeComponent`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:WideDataStructure`.

### cdif:hasDataStructureComponent

* **Cardinality:** Required, Repeatable (≥1)
* **Content:** array; each item is one of `cdi:IdentifierComponent`, `cdi:MeasureComponent`, `cdi:AttributeComponent`.
* **Description:** a list of data structure component object that associate variable with their roles in the data structure

(Inherits `cdif:hasPrimaryKey` and `cdif:hasForeignKey` from `cdi:DataStructure`.)

## cdi:DataStructureComponent (abstract)

[^ Back to TOC](#table-of-contents)

Abstract base for the role-typed components that make up a `cdi:DataStructure`. Instances are always typed as one of the concrete subtypes below. Every component binds a `cdi:RepresentedVariable` to a role inside the structure.

## cdi:AttributeComponent

[^ Back to TOC](#table-of-contents)

Role given to a represented variable in the context of a data structure to qualify observations or provide other supplementary information. Permitted in all three concrete DataStructure subtypes.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:AttributeComponent`|
|`@id`|Optional|string|
|`cdif:isDefinedByRepresentedVariable`|Optional|`cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference|
|`cdif:qualifies`|Optional, repeatable|array of inline `cdi:DataStructureComponent` or `@id` references|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:semantic`|Optional, repeatable|array; each item is either a string IRI or a `cdifConceptOrTerm` (object or `@id` reference)|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:AttributeComponent`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isDefinedByRepresentedVariable

* **Cardinality:** Optional
* **Content:** `cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference. Logical variable that contains values for this component.
* **Description:** a link (object reference) to the variable that contains values for a data structure component

### cdif:qualifies

* **Cardinality:** Optional, Repeatable
* **Content:** array of inline `cdi:DataStructureComponent` or `@id` references.
* **Description:** Reference to another variable in this dataset that this variable qualifies (provides additional context for; e.g. a measurement-channel attribute qualifying a measure variable).

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)). Identify this component definition in a global context for use in other documents.
* **Description:** an external identifier for the defined data structure component

### cdif:semantic

* **Cardinality:** Optional, Repeatable
* **Content:** array; each item is either a string IRI or a `cdifConceptOrTerm` (object or `@id` reference).
* **Description:** Qualifies the purpose or use of the component via an external controlled vocabulary.

## cdi:DimensionComponent

[^ Back to TOC](#table-of-contents)

Role given to a represented variable that acts as a coordinate axis in a multidimensional structure. Used only in `cdi:DimensionalDataStructure`. Dimensions are typically categorical (codelist-valued) or quantised continuous variables (e.g., time bins).  The value domain for the represented variable associated with this component defines the dimension space.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:DimensionComponent`|
|`cdif:isDefinedByRepresentedVariable`|**Required**|`cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference|
|`@id`|Optional|string|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:semantic`|Optional, repeatable|array; each item is either a string IRI or a `cdifConceptOrTerm`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:DimensionComponent`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isDefinedByRepresentedVariable

* **Cardinality:** Required
* **Content:** `cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference. Logical variable that contains values for this component.
* **Description:** a link (object reference) to the variable that contains values for a data structure component

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)). Identify this component definition in a global context for use in other documents.
* **Description:** an external identifier for the defined data structure component

### cdif:semantic

* **Cardinality:** Optional, Repeatable
* **Content:** array; each item is either a string IRI or a `cdifConceptOrTerm`.
* **Description:** a concept, defined term, string, or link (object reference) that specifies the meaning of the data structure component.

## cdi:IdentifierComponent

[^ Back to TOC](#table-of-contents)

Role given to a represented variable that identifies the unit (individual) that is the subject of properties specified in the record. Used in `cdi:WideDataStructure` and `cdi:LongDataStructure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:IdentifierComponent`|
|`cdif:isDefinedByRepresentedVariable`|**Required**|`cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference|
|`@id`|Optional|string|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:semantic`|Optional, repeatable|array; each item is either a string IRI or a `cdifConceptOrTerm`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:IdentifierComponent`.

### @id

* **Cardinality:** Optional
* **Content:** string, identifier for this node in the rdf graph.

### cdif:isDefinedByRepresentedVariable

* **Cardinality:** Required
* **Content:** `cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference. Logical variable that contains values for this component.
* **Description:** a link (object reference) to the variable that contains values for a data structure component

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)). Identify this component definition in a global context for use in other documents.
* **Description:** an external identifier for the defined data structure component

### cdif:semantic

* **Cardinality:** Optional, Repeatable
* **Content:** array; each item is either a string IRI or a `cdifConceptOrTerm`.
* **Description:** a concept, defined term, string, or link (object reference) that specifies the meaning of the data structure component.

## cdi:MeasureComponent

[^ Back to TOC](#table-of-contents)

Role given to a represented variable that holds the observed or derived values of the dataset. Permitted in `cdi:DimensionalDataStructure` and `cdi:WideDataStructure`. (In `cdi:LongDataStructure` the measured value is carried by `cdi:VariableValueComponent` instead.)

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:MeasureComponent`|
|`@id`|Optional|string|
|`cdif:isDefinedByRepresentedVariable`|Optional|`cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference|
|`schema:name`|Optional|string|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:semantic`|Optional, repeatable|array; each item is either a string IRI or a `cdifConceptOrTerm`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:MeasureComponent`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isDefinedByRepresentedVariable

* **Cardinality:** Optional
* **Content:** `cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference.
* **Description:** a link (object reference) to the variable that contains values for a data structure component

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Human-understandable name for the component. ISO/IEC 11179-5 naming principles may be followed.

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)). Identify this component definition in a global context for use in other documents.
* **Description:** an external identifier for the defined data structure component

### cdif:semantic

* **Cardinality:** Optional, Repeatable
* **Content:** array; each item is either a string IRI or a `cdifConceptOrTerm`.
* **Description:** a concept, defined term, string, or link (object reference) that specifies the meaning of the data structure component.

## cdi:VariableDescriptorComponent

[^ Back to TOC](#table-of-contents)

Role given to a represented variable that holds codes identifying *which* logical variable a given row in a long-format dataset is recording. Used only in `cdi:LongDataStructure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:VariableDescriptorComponent`|
|`cdif:isDefinedByDescriptorVariable`|**Required**|object — a `cdif:DescriptorVariable`|
|`@id`|Optional|string|
|`cdif:refersTo`|Optional|`@id` reference to another `cdi:DataStructureComponent`|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:semantic`|Optional, repeatable|array; each item is either a string IRI or a `cdifConceptOrTerm`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:VariableDescriptorComponent`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isDefinedByDescriptorVariable

* **Cardinality:** Required
* **Content:** object — a `cdif:DescriptorVariable` whose values map to the logical variables of the dataset (see Data Description profile).
* **Description:** Variable that provides codes for variable identification in the context of a data structure. Descriptor Variables hold values which reference the logical variables in the data set, indicating which one the associated value in the corresponding Reference Variable is a measure/value for. Descriptor Variables are presentational variables found only in Long Data Sets.

### cdif:refersTo

* **Cardinality:** Optional
* **Content:** `@id` reference to another `cdi:DataStructureComponent`.
* **Description:** reference to data structure component that is the object of a attributeComponent.

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)).
* **Description:** Identify this component definition in a global context for use in other documents.

### cdif:semantic

* **Cardinality:** Optional, Repeatable
* **Content:** array; each item is either a string IRI or a `cdifConceptOrTerm`.
* **Description:** specifies a concept that defines the meaning of a variable.

## cdi:VariableValueComponent

[^ Back to TOC](#table-of-contents)

Role given to a represented variable that carries the value of whichever logical variable the row's `VariableDescriptorComponent` identifies. Used only in `cdi:LongDataStructure`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:VariableValueComponent`|
|`@id`|Optional|string|
|`cdif:isDefinedByRepresentedVariable`|Optional|`cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:semantic`|Optional, repeatable|array; each item is either a string IRI or a `cdifConceptOrTerm`|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:VariableValueComponent`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isDefinedByRepresentedVariable

* **Cardinality:** Optional
* **Content:** `cdi:RepresentedVariable` or `cdi:InstanceVariable`, inline or `@id` reference.
* **Description:** a link (object reference) to the variable that contains values for a data structure component

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)). Identify this component definition in a global context for use in other documents.
* **Description:** an external identifier for the defined data structure component

### cdif:semantic

* **Cardinality:** Optional, Repeatable
* **Content:** array; each item is either a string IRI or a `cdifConceptOrTerm`.
* **Description:** specifies a concept that defines the meaning of a variable.

## cdif:PrimaryKey

[^ Back to TOC](#table-of-contents)

An ordered set of variables whose values uniquely identify a record in the dataset. This is the same `cdif:PrimaryKey` that `cdif:hasPrimaryKey` takes at dataset level — there is no separate `cdif:PrimaryKey` class, so a structure-level key and a dataset-level key can be one node referenced from both places.

Position is **explicit**, in `cdif:value` on a `cdi:ComponentPosition` wrapper. It is not implied by array order.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdif:PrimaryKey`|
|`cdif:isComposedOf`|**Required**, repeatable (≥1)|array of `cdi:ComponentPosition` objects|
|`@id`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdif:PrimaryKey`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isComposedOf

* **Cardinality:** Required, Repeatable (≥1)
* **Content:** array of `cdi:ComponentPosition` objects. Each requires `@type` containing `cdi:ComponentPosition`, `cdif:indexes` (an `@id` reference — an inline variable definition is **not** permitted, because the variable is declared once in `schema:variableMeasured` and referenced from the key), and `cdif:value` (1-based position, default `1`).
* **Description:** Ordered list of `cdi:ComponentPosition` wrappers, one per key component. Each wrapper holds a `cdif:value` (the 1-based integer position, default `1`) for its position, and `cdif:indexes` (an `@id`-reference to the variable used at that position in the key -- an inline variable definition is **not** permitted)

## cdif:ForeignKey

[^ Back to TOC](#table-of-contents)

A set of represented variables whose values match a primary key in another dataset, expressing a cross-dataset reference.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdif:ForeignKey`|
|`cdif:isComposedOf`|**Required**, repeatable (≥1)|array of `cdi:ComponentPosition` objects, same shape as on `cdif:PrimaryKey`|
|`cdif:references`|**Required**|`@id` reference to a `cdif:PrimaryKey` in a different dataset|
|`@id`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdif:ForeignKey`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### cdif:isComposedOf

* **Cardinality:** Required, Repeatable (≥1)
* **Content:** array of `cdi:ComponentPosition` objects, same shape as on `cdif:PrimaryKey`: `@type`, `cdif:indexes` (`@id` reference only) and `cdif:value` are all required. Until 2026-09-25 only `@type` was required here, so a wrapper naming no variable and no position validated.
* **Description:** Ordered list of `cdi:ComponentPosition` wrappers, one per key component. Each wrapper holds a `cdif:value` (the 1-based integer position, default `1`) for its position, and `cdif:indexes` (an `@id`-reference to the variable used at that position in the key -- an inline variable definition is **not** permitted)

### cdif:references

* **Cardinality:** Required
* **Content:** `@id` reference to a `cdif:PrimaryKey` in a different dataset.
* **Description:** object reference to the target of the foreign key. Required: a foreign key that references nothing is not a foreign key

## cdi:RepresentedVariable

[^ Back to TOC](#table-of-contents)

A conceptual variable bound to a substantive value domain — *logical* in the sense that it is not tied to a particular physical data type or column position. Components in a DataStructure reference RepresentedVariables to indicate which logical variable plays which role. RepresentedVariables are the same thing across wide / long / dimensional structures, which is what lets the same dataset be presented in more than one layout.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:RepresentedVariable`|
|`@id`|Optional|string|
|`schema:name`|Optional|string|
|`cdif:displayLabel`|Optional, repeatable|array of: string or language-tagged value (`@value` with `@language`)|
|`cdif:definition`|Optional|string|
|`cdif:externalDefinition`|Optional|object — reference to an external (e.g., SKOS) definition|
|`cdif:descriptiveText`|Optional|string|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:hasIntendedDataType`|Optional|one of: string IRI, or `cdifConceptOrTerm` `@id` reference|
|`cdif:describedUnitOfMeasure`|Optional|string, [object reference](#object-reference), DefinedTerm, or skos:Concept|
|`cdif:simpleUnitOfMeasure`|Optional|string|
|`cdif:unitOfMeasureKind`|Optional|one of: string, `cdifConceptOrTerm` `@id` reference|
|`cdif:measures`|Optional|inline [`cdi:UnitType`](#cdiunittype) or `@id` reference to one|
|`cdif:takesSubstantiveValuesFrom`|Optional|inline `cdif:SubstantiveValueDomain` or `@id` reference|
|`cdif:takesSentinelValuesFrom`|Optional, repeatable|array of inline `cdif:SentinelValueDomain` or `@id` references|
|`cdif:usesConcept`|Optional, repeatable|array of inline objects or `@id` references|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:RepresentedVariable`.

### @id

* **Cardinality:** Optional
* **Content:** string. Identifier for this node in the rdf graph.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** string used to identify the variable in data.

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** A human-readable display label for the object for use in user interfaces.

### cdif:definition

* **Cardinality:** Optional
* **Content:** string
* **Description:** Natural-language meaning of the variable. May be given together with `cdif:externalDefinition`.

### cdif:externalDefinition

* **Cardinality:** Optional
* **Content:** object — reference to an external (e.g., SKOS) definition.
* **Description:** A reference to an external definition of a concept (that is, a concept which is described outside the content of the DDI-CDI metadata description). An example is a SKOS concept. The definition property is assumed to duplicate the external one referenced if externalDefinition is used. Other corresponding properties are assumed to be included unchanged if used.

### cdif:descriptiveText

* **Cardinality:** Optional
* **Content:** string
* **Description:** free text explanation of the variable's intention.

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)).
* **Description:** Identify this variable definition in a global context for use in other documents.


### cdif:hasIntendedDataType

* **Cardinality:** Optional
* **Content:** one of: string IRI, or `cdifConceptOrTerm` `@id` reference.
* **Description:** The physical datatype intended to be used for values of this variable. Supports the optional use of an external controlled vocabulary.Recommended values are XML Schema datatypes (`xsdDataType`).

### cdif:describedUnitOfMeasure

* **Cardinality:** Optional
* **Content:** string, [object reference](#object-reference), DefinedTerm, or skos:Concept
* **Description:** The unit in which the data values are measured (kg, pound, euro), expressed as a value from a controlled system of entries (i.e., QDT). Supports the provision of an identifier for the entry in the authoritative source (a URI, etc.), and the specific vocabulary.

### cdif:simpleUnitOfMeasure

* **Cardinality:** Optional
* **Content:** string
* **Description:** The unit in which the data values are measured (kg, pound, euro), expressed as a simple string, in cases where no additional information is available (in the legacy system) or needed (as in the case of broad agreement within the community of use [i.e., ISO country codes, currencies, etc. in SDMX])

### cdif:unitOfMeasureKind

* **Cardinality:** Optional
* **Content:** one of: string, `cdifConceptOrTerm` `@id` reference.
* **Description:** Kind of unit of measure, so that it may be prone to translation to equivalent UOMs. Example values include "acceleration," "temperature," "salinity", etc. This description exists at the conceptual level, indicating a limitation on the type of representations which may be used for the variable as it is made more concrete.

### cdif:measures

* **Cardinality:** Optional
* **Content:** inline [`cdi:UnitType`](#cdiunittype) or `@id` reference to one.
* **Description:** the unit type (kind of objects of interest) the variable measures

### cdif:takesSubstantiveValuesFrom

* **Cardinality:** Optional
* **Content:** inline `cdif:SubstantiveValueDomain` or `@id` reference.
* **Description:** Specifies the set of substantive values for this variable - the set of valid, meaningful values

### cdif:takesSentinelValuesFrom

* **Cardinality:** Optional, Repeatable
* **Content:** array of inline `cdif:SentinelValueDomain` or `@id` references.
* **Description:** Sentinel (missing / not-applicable) value domain(s) for this variable. Added at the Data Description profile level; not present at the Discovery level; disallowed at the Data Structure level where the property lives on the RepresentedVariable.

### cdif:usesConcept

* **Cardinality:** Optional, Repeatable
* **Content:** array of inline objects or `@id` references 
* **Description:** specifies the concept(s) that this variable expresses or aligns with.

# Value types

[^ Back to TOC](#table-of-contents)

Structures that recur as property values in this profile but are not classes in their own right.

## Object reference

[^ Back to TOC](#table-of-contents)

A reference to a node defined elsewhere, by its `@id`; this guide calls it an "`@id` reference". It is sealed: `@id` is required and no other property is permitted.

```json
{"@id": "https://example.org/structure/wide-1"}
```

## schema:Identifier

[^ Back to TOC](#table-of-contents)

A reusable identifier wrapper following the schema.org `schema:PropertyValue` pattern. **Union-type policy:** in CDIF profile UML models an attribute typed `schema:Identifier` / `schema:PropertyValue` is represented as a single attribute of that class. The JSON Schema requires a `schema:PropertyValue` object with `@type` and at least one of `schema:value` or `schema:url`; a plain string is not accepted at the `schema:identifier` properties documented in this guide.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `schema:PropertyValue`|
|`schema:value`|Required if no `schema:url`|string|
|`schema:url`|Required if no `schema:value`|string (URI)|
|`schema:propertyID`|Optional|string, or `@id` reference for a URI-shaped scheme identifier|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `schema:PropertyValue`.

### schema:propertyID

* **Cardinality:** Optional
* **Content:** string, or `@id` reference for a URI-shaped scheme identifier
* **Description:** Identifier scheme (e.g., DOI, ARK). Values from [https://registry.identifiers.org/registry/](https://registry.identifiers.org/registry/) are recommended for interoperability.

### schema:value

* **Cardinality:** Choice: at least one of `schema:value`, `schema:url` is required
* **Content:** string
* **Description:** The identifier value, e.g., `10.5066/F7VX0DMQ`.

### schema:url

* **Cardinality:** Choice: at least one of `schema:value`, `schema:url` is required
* **Content:** string (URI)
* **Description:** Resolvable URL form of the identifier, e.g., `https://doi.org/10.5066/F7VX0DMQ`.

## cdifConceptOrTerm

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Data Description profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdifconceptorterm)*.*

A shared `$defs` type that accepts any of: an `@id` object reference, an inline `schema:DefinedTerm`, or a `skos:Concept` as defined in the CDIF Concept Scheme profile. Used wherever a property value can be either an external controlled-vocabulary concept or an inline definedTerm.

Used in this profile in `cdif:semantic`, `cdif:hasIntendedDataType`, `cdif:describedUnitOfMeasure`, `cdif:unitOfMeasureKind`, and similar slots.

# Classes referenced from other CDIF profiles

[^ Back to TOC](#table-of-contents)

These classes appear in the DataStructure UML model because the profile references them, but their authoritative definitions live in other profiles. The property tables below are copied here so this guide stands alone (the dcat:CatalogRecord section points to the Core guide instead); the upstream definition is cited in each section header.

|class|`@type` token|authoritative definition|
|-|-|-|
|[dcat:CatalogRecord](#dcatcatalogrecord)|`schema:Dataset` (additionalType `dcat:CatalogRecord`)|CDIF Core profile|
|[schema:DataDownload](#schemadatadownload)|`schema:DataDownload`|CDIF Core profile|
|[schema:DefinedTerm](#schemadefinedterm)|`schema:DefinedTerm`|CDIF Core profile|
|[cdi:UnitType](#cdiunittype)|`cdi:UnitType`|metadataBuildingBlocks `cdifRepresentedVariable`|
|[cdif:DescriptorVariable](#cdifdescriptorvariable)|`cdi:DescriptorVariable`|metadataBuildingBlocks `cdifDescriptorVariable`|
|[cdif:DescriptorValueDomain](#cdifdescriptorvaluedomain)|`cdi:DescriptorValueDomain`|metadataBuildingBlocks `cdifDescriptorVariable`|
|[cdif:SubstantiveValueDomain](#cdifsubstantivevaluedomain)|`cdif:SubstantiveValueDomain`|CDIF Data Description profile|
|[cdif:SentinelValueDomain](#cdifsentinelvaluedomain)|`cdif:SentinelValueDomain`|CDIF Data Description profile|
|[cdif:EnumerationDomain](#cdifenumerationdomain)|`cdif:EnumerationDomain`|CDIF Data Description profile|
|[CdifCodelistConcept](#cdifcodelistconcept)|`skos:Concept`|CDIF Codelist profile|
|[cdi:ValueAndConceptDescription](#cdivalueandconceptdescription)|`cdi:ValueAndConceptDescription`|CDIF Data Description profile|

The `cdifConceptOrTerm` union, also defined in the Data Description profile, is described under [Value types](#cdifconceptorterm).

## dcat:CatalogRecord

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Core profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#dcatcatalogrecord)*.*

* The class used to provide information about the metadata record itself. Used here as the `schema:additionalType` of the `schema:subjectOf` node that carries the profile's `dcterms:conformsTo` declaration (see the example under [2. Conformance](#2-conformance)). The property table is not copied here; see the Core guide's [dcat:CatalogRecord](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#dcatcatalogrecord) section. In brief:
  * **@id** and **schema:about:** Required (the record's own identifier, and an `@id` reference to the resource it describes).
  * **@type:** Required, contains `schema:Dataset`.
  * **schema:additionalType:** Required, contains `{"@id": "dcat:CatalogRecord"}`.
  * **dcterms:conformsTo:** Required. For the Data Structure profile it must include `https://w3id.org/cdif/data_structure/2.0`; a record that also conforms to Core, Discovery, Data Description (etc.) lists those profile identifiers as well.

## schema:DataDownload

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Core profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#data-download)*.*

File-based access to a resource via URL. The DataDownload object provides a link to the resource content along with information about the serialisation format and conventions. The Data Structure profile adds `cdif:isStructuredBy` to this class (see [Properties added](#properties-added-to-schemadatadownload-in-schemadataset) above).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|string.uri|
|`schema:contentUrl`|**Required**, except on a bundle distribution|string.uri|
|`cdif:isStructuredBy`|**Required** on at least one DataDownload, repeatable|see [cdif:isStructuredBy](#cdifisstructuredby)|
|`@id`|Optional|string.uri|
|`schema:name`|Optional|string|
|`schema:description`|Optional|string|
|`schema:encodingFormat`|Optional, repeatable|string (MIME type)|
|`schema:contentSize`|Optional|string|
|`spdx:checksum`|Optional|spdx:Checksum (`@type`, `spdx:algorithm` and `spdx:checksumValue` required)|
|`dcterms:conformsTo`|Optional, repeatable|object reference|
|`schema:provider`|Optional, repeatable|object reference, Person, or Organization|

### @id

* **Cardinality:** Optional
* **Content:** string.uri
* **Description:** Node identifier; only necessary when the node will be referenced elsewhere in the graph.

### @type

* **Cardinality:** Required, Repeatable — `"schema:DataDownload"`, other types optional
* **Content:** string.uri

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Identifies this download option in user interfaces.

### schema:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** free text description of the data download process and product.

### schema:contentUrl

* **Cardinality:** Required, except on a bundle distribution (one also typed `schema:Collection`), which must instead list its member files in `schema:hasPart`
* **Content:** string.uri
* **Description:** An http URI that directly GETs the content of the distribution, in the format given by schema:encodingFormat. Equivalent to dcat:accessURL. If a bundle omits it, the Dataset must give a landing page in `schema:url`.

### schema:encodingFormat

* **Cardinality:** Optional, Repeatable
* **Content:** string (MIME type)
* **Description:** Identifier for format from a registry.

### schema:contentSize

* **Cardinality:** Optional
* **Content:** string
* **Description:** File size of the download, preferably a byte count (e.g. "245000"); a size with a unit such as "2.5 MB" is accepted.

### spdx:checksum

* **Cardinality:** Optional
* **Content:** spdx:Checksum (`@type`, `spdx:algorithm` and `spdx:checksumValue` required)
* **Description:** Checksum that is a 'footprint' of the described file, to allow testing for modification.

### dcterms:conformsTo

* **Cardinality:** Optional, Repeatable
* **Content:** object reference
* **Description:** Identifier(s) for specification(s) the distribution conforms to. Recommended to enable machine-actionable data access.

### schema:provider

* **Cardinality:** Optional, Repeatable
* **Content:** object reference, Person, or Organization
* **Description:** The agent responsible for access to the described resource. Use the contact for this agent to report access problems.

### cdif:isStructuredBy

* See [Properties added](#cdifisstructuredby).

## schema:DefinedTerm

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Core profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#defined-term)*.*

A term from a controlled vocabulary. Used as the value type for `cdif:semantic`, unit-of-measure, and similar properties when the term is supplied as a structured object rather than a bare IRI string.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|string.uri|
|`schema:name`|Required if no `identifier` or `termCode`|string|
|`schema:identifier`|Required if no `name` or `termCode`|string.uri or PropertyValue-(identifier)|
|`schema:termCode`|Required if no `name` or `identifier`|string|
|`schema:inDefinedTermSet`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable — `"DefinedTerm"`
* **Content:** string.uri

### schema:name

* **Cardinality:** Required if no `identifier` or `termCode`
* **Content:** string
* **Description:** Label for the term.

### schema:identifier

* **Cardinality:** Required if no `name` or `termCode`
* **Content:** string.uri or PropertyValue-(identifier)
* **Description:** an external identifier, ideally a resolvable URI, for the defined term.

### schema:termCode

* **Cardinality:** Required if no `name` or `identifier`
* **Content:** string
* **Description:** Representative code for this term within the controlled vocabulary. Analogous to `skos:notation`.

### schema:inDefinedTermSet

* **Cardinality:** Optional
* **Content:** string
* **Description:** Name of the controlled vocabulary responsible for this term.

## cdi:UnitType

[^ Back to TOC](#table-of-contents)

*Authoritative definition: `_sources/cdifDataType/cdifRepresentedVariable/` (`$defs/UnitType`) in* [*metadataBuildingBlocks*](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks)*.*

A type or class of objects of interest (units): the type of unit (population) a variable measures. Used here as the value of `cdif:measures` on a `cdi:RepresentedVariable`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:UnitType`|
|`@id`|Optional|string|
|`schema:name`|Optional|string|
|`cdif:displayLabel`|Optional, repeatable|array of: string or language-tagged value (`@value` with `@language`)|
|`cdif:definition`|Optional|string|
|`cdif:externalDefinition`|Optional|object — reference to an external (e.g., SKOS) definition|
|`cdif:descriptiveText`|Optional|string|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`cdif:usesConcept`|Optional, repeatable|array of inline `skos:Concept` objects or `@id` references|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:UnitType`

### @id

* **Cardinality:** Optional
* **Content:** string

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Human-understandable name (linguistic signifier, word, phrase, or mnemonic) for the unit type.

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** A human-readable display label for the object for use in user interfaces.

### cdif:definition

* **Cardinality:** Optional
* **Content:** string
* **Description:** Natural-language definition. May be given together with `cdif:externalDefinition`.

### cdif:externalDefinition

* **Cardinality:** Optional
* **Description:** a reference to an external resource that defines a variable
* **Content:** object — reference to an external (e.g., SKOS) definition.

### cdif:descriptiveText

* **Cardinality:** Optional
* **Content:** string
* **Description:** free text description of the unit of measure type.

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)).
* **Description:** Identify this unit type in a global context for use in other documents.

### cdif:usesConcept

* **Cardinality:** Optional, Repeatable
* **Content:** array of inline `skos:Concept` objects or `@id` references
* **Description:** specifies the concept(s) that this unit type expresses or aligns with.

## cdif:DescriptorVariable

[^ Back to TOC](#table-of-contents)

*Authoritative definition: `_sources/cdifDataType/cdifDescriptorVariable/` in* [*metadataBuildingBlocks*](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks)*.*

A presentational variable found only in long-format datasets. Its values reference the logical variables whose values populate the row — i.e., a `DescriptorVariable` answers "which represented variable's value is in this row's value column?" Referenced from `cdi:VariableDescriptorComponent.cdif:isDefinedByDescriptorVariable`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:DescriptorVariable`|
|`schema:name`|**Required**|string|
|`cdif:hasValuesFrom`|**Required**|`cdif:DescriptorValueDomain` (inline)|
|`@id`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:DescriptorVariable`

### @id

* **Cardinality:** Optional
* **Content:** string

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** Human-understandable name (linguistic signifier, word, phrase, or mnemonic). May follow ISO/IEC 11179-5 naming principles.

### cdif:hasValuesFrom

* **Cardinality:** Required
* **Content:** `cdif:DescriptorValueDomain` (inline)
* **Description:** Enumerates the codes that can appear in the descriptor column, each paired (via `cdif:isDefinedBy`) with the represented variable that the code names.

## cdif:DescriptorValueDomain

[^ Back to TOC](#table-of-contents)

*Authoritative definition: `_sources/cdifDataType/cdifDescriptorVariable/` (`$defs/DescriptorValueDomain`).*

The set of permissible values for a variable playing the role of a variable descriptor component. Each entry pairs a code (`cdif:value`) with the represented variable that the code identifies (`cdif:isDefinedBy`).

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdi:DescriptorValueDomain`|
|`cdif:takesValuesFrom`|**Required**, repeatable (≥1)|array of objects, each with `cdif:value` and `cdif:isDefinedBy`|
|`@id`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdi:DescriptorValueDomain`

### @id

* **Cardinality:** Optional
* **Content:** string

### cdif:takesValuesFrom

* **Cardinality:** Required, Repeatable (≥1)
* **Content:** array of objects. Each item has:
  * **cdif:value** (required, string) — the code as it appears in the descriptor column.
  * **cdif:isDefinedBy** (required) — inline `cdi:RepresentedVariable` or `@id` reference to a represented variable defined elsewhere in the document.
* **Description:** definition of an enumeration domain that contains valid values to populate the descriptor variable, or a link (object reference) to an enumeration domain.

## cdif:SubstantiveValueDomain

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Data Description profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdifsentinelvaluedomain-cdifsubstantivevaluedomain)*.*

The substantive (meaningful-value) domain of a `cdi:RepresentedVariable`. Differs from `cdif:SentinelValueDomain` only in the `@type` value: `cdif:SubstantiveValueDomain` vs. `cdif:SentinelValueDomain`. May be an enumerated codelist or a value space described via `cdi:ValueAndConceptDescription`.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdif:SubstantiveValueDomain`|
|`cdif:takesValuesFrom`|Required if no `cdif:recommendedDataType`|`cdif:EnumerationDomain` inline or `@id` reference|
|`cdif:recommendedDataType`|Required if no `cdif:takesValuesFrom`; repeatable|array of xsd data type strings|
|`cdif:displayLabel`|Optional, repeatable|array of: string or language-tagged value (`@value` with `@language`)|
|`cdif:isDescribedBy`|Optional|`cdi:ValueAndConceptDescription` inline or `@id` reference|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdif:SubstantiveValueDomain`

### cdif:takesValuesFrom

* **Cardinality:** Choice-at least one of cdif:takesValuesFrom, cdif:recommendedDataType is required
* **Content:** `cdif:EnumerationDomain` inline or `@id` reference.
* **Description:** Wrapper around a CDIF codelist that defines the enumerated values for this domain.

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** A human-readable display label for the object for use in user interfaces.

### cdif:recommendedDataType

* **Cardinality:** Choice-at least one of cdif:recommendedDataType, cdif:takesValuesFrom is required; Repeatable
* **Content:** array of xsd data type strings.
* **Description:** One or more XSD data type tokens recommended for values from this domain. Required if `cdif:takesValuesFrom` is not provided; a SubstantiveValueDomain node MUST carry at least one of `cdif:takesValuesFrom` or `cdif:recommendedDataType`.

### cdif:isDescribedBy

* **Cardinality:** Optional
* **Content:** `cdi:ValueAndConceptDescription` inline or `@id` reference.
* **Description:** Formal description (ranges, patterns, classification level, expressions) of the values this domain admits.

## cdif:SentinelValueDomain

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Data Description profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdifsentinelvaluedomain-cdifsubstantivevaluedomain)*.*

The sentinel (missing / not-applicable / N/A code) value domain of a `cdi:RepresentedVariable`. Property set is the same as `cdif:SubstantiveValueDomain` (see above); only the `@type` differs (`cdif:SentinelValueDomain`). A represented variable may have multiple sentinel domains referenced from `cdif:takesSentinelValuesFrom`.

## cdif:EnumerationDomain

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Data Description profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdifenumerationdomain)*.*

A wrapper acting as an extension point that allows a CDIF Codelist to be documented as an enumerated value domain.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string, contains `cdif:EnumerationDomain`|
|`cdif:references`|Required if no `schema:description`|CDIF Codelist (`skos:ConceptScheme`) or `@id` reference to one|
|`schema:description`|Required if no `cdif:references`|string|
|`schema:identifier`|Optional|inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier))|
|`schema:name`|Optional|string|
|`cdif:purpose`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string, contains `cdif:EnumerationDomain`

### schema:identifier

* **Cardinality:** Optional
* **Content:** inline `schema:PropertyValue` (see [schema:Identifier](#schemaidentifier)).
* **Description:** Identifier for this enumeration domain.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Label to identify this domain in user interfaces, if different from the underlying codelist's name.

### cdif:references

* **Cardinality:** Choice-at least one of cdif:references, schema:description is required. A domain must state its values either by naming the codelist that defines them or in prose.
* **Content:** CDIF Codelist (`skos:ConceptScheme`) or `@id` reference to one.
* **Description:** The codelist whose notation values define the allowed values of this enumeration domain.

### schema:description

* **Cardinality:** Choice-at least one of schema:description, cdif:references is required.
* **Content:** string
* **Description:** Prose statement of the values this domain admits.

### cdif:purpose

* **Cardinality:** Optional
* **Content:** string
* **Description:** Intent or reason for the enumerated domain.

## CdifCodelistConcept

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Codelist profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist/blob/main/CDIFCodelistImplementationGuide.md)*.*

A SKOS Concept constrained for CDIF codelist use. Must have a resolvable `@id`, `skos:inScheme`, `skos:notation`, and `skos:prefLabel`. Because JSON-LD is an open-world implementation, any other SKOS properties may be included. Used here as the value type of the codelist concepts that populate a `cdif:EnumerationDomain` referenced from a `cdif:SubstantiveValueDomain`.

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string|
|`@type`|**Required**|contains `skos:Concept`|
|`skos:inScheme`|**Required**, repeatable|object reference or array of object references|
|`skos:prefLabel`|**Required**|string, language-tagged value, or array|
|`skos:notation`|**Required**|string|
|`skos:broader`|Required if this concept is a `skos:narrower` value; repeatable|object reference or array of object references|
|`skos:definition`|Optional|string, language-tagged value, or array|
|`skos:narrower`|Optional, repeatable|inline concept or array of inline concepts|

### @id

* **Cardinality:** Required
* **Content:** string
* **Description:** Globally unique, resolvable URI for this concept.

### skos:inScheme

* **Cardinality:** Required, Repeatable
* **Content:** object reference or array of object references
* **Description:** The concept scheme this concept belongs to. Required for CDIF codelist concepts.

### skos:prefLabel

* **Cardinality:** Required
* **Content:** string, language-tagged value, or array
* **Description:** Preferred lexical label for this concept. A single string, a single language-tagged value, or an array of language-tagged values. Each language should appear at most once.

### skos:notation

* **Cardinality:** Required
* **Content:** string
* **Description:** Classification code for this concept within a scheme.

### skos:definition

* **Cardinality:** Optional
* **Content:** string, language-tagged value, or array
* **Description:** Formal definition of this concept. Optional for CDIF codelist concepts. A string, a language-tagged value, or an array of them.

### skos:narrower

* **Cardinality:** Optional, Repeatable
* **Content:** inline concept or array of inline concepts
* **Description:** Narrower (child) concepts. If present, each inline concept must also declare `skos:broader` pointing back to the parent concept. Both `skos:narrower` and `skos:broader` must be explicit in CDIF codelists.

### skos:broader

* **Cardinality:** Required if this concept appears as a `skos:narrower` value; Repeatable
* **Content:** object reference or array of object references
* **Description:** Broader (parent) concepts. Required on any concept that appears as a `skos:narrower` value of another concept. CDIF requires both directions to be explicit for hierarchy traversal.

## cdi:ValueAndConceptDescription

[^ Back to TOC](#table-of-contents)

*Authoritative definition:* [*CDIF Data Description profile*](https://github.com/Cross-Domain-Interoperability-Framework/profile-datadescription/blob/main/CDIFDataDescriptionImplementationGuide.md#cdivalueandconceptdescription)*.*

A formal description of a set of values — used when the substantive value domain is non-enumerated and must be characterised by patterns, ranges, expressions, or classification level rather than a discrete list.

|property|cardinality|content|
|-|-|-|
|`cdif:classificationLevel`|Optional|enumeration: `Continuous`, `Interval`, `Nominal`, `Ordinal`, `Ratio`|
|`cdif:description`|Optional|string|
|`cdif:formatPattern`|Optional|string|
|`cdif:logicalExpression`|Optional|string|
|`cdif:maximumValueExclusive`|Optional|string|
|`cdif:maximumValueInclusive`|Optional|string|
|`cdif:minimumValueExclusive`|Optional|string|
|`cdif:minimumValueInclusive`|Optional|string|
|`cdif:regularExpression`|Optional|string|

### cdif:classificationLevel

* **Cardinality:** Optional
* **Content:** enumeration: `Continuous`, `Interval`, `Nominal`, `Ordinal`, `Ratio`.
* **Description:** Type of measurement-level relationship. Use where appropriate for the representation type.

### cdif:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** Human-readable description of the value restrictions for this domain.

### cdif:formatPattern

* **Cardinality:** Optional
* **Content:** string
* **Description:** A pattern for numbers or dates as described in Unicode Locale Data Markup Language (LDML) Part 3 (Numbers) and Part 4 (Dates). Examples: `#,##0.###` for a decimal number; `yyyy.MM.ddTHH:mm:ss zzz` for a datetime.

### cdif:logicalExpression

* **Cardinality:** Optional
* **Content:** string
* **Description:** A logical expression where the values of `x` making the expression true are the members of the set of valid values. For example: `(all reals x such that x > 0)`.

### cdif:maximumValueExclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** Maximum valid value (exclusive). Per W3C "Metadata Vocabulary for Tabular Data" §5.11.2.

### cdif:maximumValueInclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** Maximum valid value (inclusive). Per W3C "Metadata Vocabulary for Tabular Data" §5.11.2.

### cdif:minimumValueExclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** Minimum valid value (exclusive).

### cdif:minimumValueInclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** Minimum valid value (inclusive).

### cdif:regularExpression

* **Cardinality:** Optional
* **Content:** string
* **Description:** A [regular expression](https://en.wikipedia.org/wiki/Regular_expression) that defines the valid syntax for value strings in this domain.

# Validation

[^ Back to TOC](#table-of-contents)

Two validators ship with this repository:

* **JSON Schema** — `cdifDataStructureStructuredSchema.json` (Draft 2020-12), generated from the source register.
* **SHACL** — `dataStructureRules.shacl`, a self-contained shapes graph merged from every composing building block plus the profile-level shapes.

```bash
python FrameAndValidate.py examples/<file>.json --validate \
  --schema cdifDataStructureStructuredSchema.json \
  --frame CDIFDataStructure-frame.jsonld
```

Validation is **open-world**: properties not described by the profile are allowed.

# Provenance of the artefacts

[^ Back to TOC](#table-of-contents)

The schema and SHACL files are generated from the canonical source register, [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks):

* `cdifDataStructureStructuredSchema.json` ← `tools/resolve_schema.py cdifDataStructure`
* `dataStructureRules.shacl` ← `tools/validate_shacl.py cdifDataStructure --emit-shapes`

Source profile directory: `_sources/profiles/cdifProfile/cdifDataStructure/`.

