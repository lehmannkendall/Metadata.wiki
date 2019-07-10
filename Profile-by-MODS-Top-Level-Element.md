### titleInfo

Most, but not all, records will include at least one top-level `titleInfo` element. The exception is a subset of archival component records from ArchivesSpace. Lacking a `titleInfo`, these are required to have a top-level `originInfo`/`dateCreated`. See an [example](https://api.lib.harvard.edu/v2/items?q=hou02652c00990).

##### Attribute Usage: `type` or `otherType`
- `type` values: abbreviated, translated, alternative, uniform
- `otherType` values are not controlled
- `titleInfo` elements that contain neither `type` nor `otherType` attributes can be considered primary titles
##### Subelements
`titleInfo` is a wrapper element

| Subelement | May occur in records from |
|:---|:---|
| `title` | Alma, JSTOR Forum, ArchivesSpace |
| `subTitle` | Alma |
| `partNumber` | Alma |
| `nonSort` | Alma |

When multiple subelements are used, their order is important and should be retained in displays to insure intelligibility.

### name

TBD

### typeOfResource
`typeOfResource` appears in Alma and JSTOR Forum records; it is not present in ArchivesSpace records. While repeatable, it is not, in fact, repeated.
Alma records can contain any of the values enumerated in the MODS 3.6 schema. All JSTOR Forum records will have the value `“still image”`.

##### Attribute Usage
`collection = "yes"`
Records from Alma representing manuscript material will contain the `typeOfResource` attribute `manuscript = "yes"`

`manuscript = "yes"`
Records from Alma representing manuscript material will contain the `typeOfResource` attribute `manuscript = "yes"`

### genre
The `genre` element is present in many Alma records, nearly all JSTOR Forum records, and all Jacques Burkhardt records.

It is not present in ArchivesSpace records, Iranian Oral History, or Milman Parry records.

### originalInfo
The `originalInfo` element is a wrapper for information about the creation or issuance of the resource.

| Subelement | May occur in records from |
|:---|:---|
| `place/placeTerm` | Alma, JSTOR Forum, ArchivesSpace |
| `publisher` | Alma |
| `copyrightDate` | Alma |
| `dateCreated` | Alma, JSTOR Forum, ArchivesSpace |
| `dateIssued` | Alma |
| `dateOther` | JSTOR Forum |

#### place
The `place` wrapper element will contain one or more `placeTerm` elements. If more than one `placeTerm` is present within a single `place` element, all `placeTerms` contain different representations of the same place.

[Example](https://api.lib.harvard.edu/v2/items/990026310040203941)

```xml
<mods:place>
  <mods:placeTerm authority="marccountry" type="code">miu</mods:placeTerm>
  <mods:placeTerm authority="marccountry" type="text">Michigan</mods:placeTerm>
</mods:place>
<mods:place>
  <mods:placeTerm type="text">Detroit</mods:placeTerm>
</mods:place>
```

Note the use of the attribute `type = "code"` in Alma records.

#### Date Elements
MODS supports seven different elements to express dates associated with the creation of a resource. Any of these may appear in LibraryCloud, but generally ArchivesSpace and JSTOR Forum dates will be in the `dateCreated` element, while Alma dates will use `dateIssued`.

##### Date Elements Attribute Usage
Date elements with no attributes or with the keyDate attribute are free-text date expressions suitable for display.

Some attributes are important for applications that use LibraryCloud metadata.

`encoding`
The encoding attribute will only occur in records from Alma, and the only value is `“marc”`. These date elements are designed to support date and date-range searching and are best omitted from displays.

`point`
These date elements designate the start and end of a date range. They support date-range searching and can be omitted from displays. There will typically be another date element better suited for display in the same `originInfo` element or in a sibling `originInfo` element.

`keyDate`
The keyDate attribute only appears in JSTOR Forum records. It duplicates dateCreated [lacking attributes] in `dateOther` with `keyDate="yes"`.

```xml
<mods:originInfo>
  <mods:dateOther keyDate="yes">early/mid 20th century</mods:dateOther>
  <mods:dateCreated point="start">1910</mods:dateCreated>
  <mods:dateCreated point="end">1960</mods:dateCreated>
  <mods:dateCreated>early/mid 20th century</mods:dateCreated>
</mods:originInfo>
```

### language
All Alma records contain one or more coded language designation in a `languageTerm` element. The primary language code will also be available as text in a second `languageTerm` element in the same language parent element. `languageTerms` for different languages, as opposed to different ways of expressing the same language, will be in separate language elements.  

Use the `type` attribute to select between code and text values.

```xml
<mods:language>
  <mods:languageTerm authority="iso639-2b" type="code">per </mods:languageTerm>
  <mods:languageTerm authority="iso639-2b" type="text">Persian </mods:languageTerm>
```

JSTOR Forum records do not contain language information, so for the purposes of LibraryCloud, the following has been added to all records derived from JSTOR Forum:

```xml
<mods:languageTerm type="code">zxx</mods:languageTerm>
<mods:languageTerm type="text">No linguistic content</mods:languageTerm>
```

In ArchivesSpace records, language is set at the collection-level and may not be accurate for all items in the collection. For that reason, item level records derived from ArchivesSpace contain.

```xml
<mods:languageTerm authority="iso639-2b" type="code">und</mods:languageTerm>
<mods:languageTerm authority="iso639-2b" type="text">Undefined</mods:languageTerm>
```

### location
The two most important uses of location in LibraryCloud records are for 1) information about the Harvard repository holding the material, and 2) links to digital content.

#### physicalLocation
There can be none, one, or several `location` elements each containing one `physicalLocation`. Instances of `physicalLocation` that represent Harvard holdings will contain the attribute `displayLabel="Harvard repository"`. Most of these will also contain a `valueURI` attribute with a URI from International Standard Name Identifier (ISNI) or the Library of Congress Name Authority File (LCNAF).

#### url

- `mods:url access="raw object"` designates deliverable digital content in the DRS.
- `mods:url access="preview"` designates thumbnail images for content in the DRS.
- `mods:url access="object in context"` links to the bibliographic record for the digital content from the DRS within a curated collection site. The specific collection will be indicated with a displayLabel attribute, e.g., `displayLabel="Harvard Digital Collections"`.

### physicalDescription

TBD

#### extent

#### form

#### note

### abstract
Records from Alma, JSTOR Forum, and ArchivesSpace may contain in the `abstract` element.

### tableOfContents
Only Alma records can contain in the `tableOfContents` element.

### targetAudience
almost non-existent in LibraryCloud

### part
almost non-existent in LibraryCloud

### note
TBD

### subject
`subject` is a wrapper element.

### classification
In LibraryCloud, only Alma ...

### relatedItem
ALMA

The MODS `relatedItem type` attribute contains enumerated values: `preceding`, `succeeding`, `original`, `host`, `constituent`, `series`, `otherVersion`, `otherFormat`, `isReferencedBy`, `references`, `reviewOf`. Examples in _Appendix TBD_.

Alternatively, the `otherType` attribute ...

See _Special Topics: Hierarchical Description_ for other uses of `relatedItem`.

### accessCondition
`displayLabel - "copyright"`
`type = "useAndReproduction"`

### extension
LibraryCloud records will contain one or more MODS `extension` elements to augment the basic descriptive metadata record.

Some extensions carry descriptive metadata that cannot otherwise be expressed in MODS: style, culture, and materials, techniques, and support.
- `cdwalite:cultureWrap`
- `cdwalite:indexingMaterialsTechSet`
- `cdwalite:styleWrap`

The other category of extensions supplements the original metadata with related metadata from other systems, with administrative information, or with metadata values normalized to support particular functions. These extensions are
- `DRSMetadata`  
- `librarycloud`
- `sets`

For details, see _Appendix 1: MODS Extensions_, below.

### recordInfo
A LibraryCloud record will contain one or more `recordInfo` wrapper elements, with at most one occurrence per level of hierarchy. That is, each `relatedItem` may also include a `recordInfo` element that applies specifically to the content of that related item. The primary `recordInfo`--the one that applies to the record as a whole--occurs at the top level of the record. Only the primary `recordInfo` will include the source attribute.

The subelements within the primary `recordInfo` element vary by source, but all will include `recordIdentifier` and `recordChangeDate`.

JSTOR Forum Example:
``` xml
<mods:recordInfo>
  <mods:recordContentSource authority="marcorg">MH</mods:recordContentSource>
  <mods:recordContentSource authority="marcorg">MH-VIA </mods:recordContentSource>
  <mods:recordChangeDate encoding="iso8601">20181109</mods:recordChangeDate>
  <mods:recordIdentifier source="MH:VIA">8000464237_urn-3:FHCL.JUD:9806298</mods:recordIdentifier>
  <mods:languageOfCataloging>
    <mods:languageTerm>eng</mods:languageTerm>
  </mods:languageOfCataloging>
</mods:recordInfo>
```

Alma Example:
``` xml
<mods:recordInfo>
  <mods:recordCreationDate encoding="marc">821202</mods:recordCreationDate>
  <mods:recordChangeDate encoding="iso8601">20180528</mods:recordChangeDate>
  <mods:recordIdentifier source="MH:ALMA">990000000020203941</mods:recordIdentifier>
  <mods:recordOrigin>
    Converted from MARCXML to MODS version 3.6 using MARC21slim2MODS3-6.xsl (Revision 1.117 2017/02/14)
  </mods:recordOrigin>
</mods:recordInfo>
```

ArchivesSpace Example:
``` xml
<mods:recordInfo>
  <mods:recordChangeDate encoding="iso8601">20190523</mods:recordChangeDate>
  <mods:recordIdentifier source="MH:OASIS">hua03010c00264</mods:recordIdentifier>
</mods:recordInfo>
```