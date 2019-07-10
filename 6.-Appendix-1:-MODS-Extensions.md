### cdwalite:cultureWrap
`cultureWrap` is a wrapper element containing a single `cdwalite:culture` element. Multiple cultures will appear in separate extensions. This extension only occurs in JSTOR Forum records.

``` xml
<mods:extension>
  <cdwalite:cultureWrap xmlns:cdwalite="http://www.getty.edu/research/conducting_research/standards/cdwa/cdwalite">
    <cdwalite:culture>Egyptian</cdwalite:culture>
  </cdwalite:cultureWrap>
</mods:extension>
```

### cdwalite:indexingMaterialsTechSet
`indexingMaterialsTechSet` is a wrapper element containing a single `cdwalite:termMaterialsTech` element. Multiple materials or techniques will appear in separate extensions. This extension only occurs in JSTOR Forum records.

``` xml
<mods:extension>
  <cdwalite:indexingMaterialsTechSet xmlns:cdwalite="http://www.getty.edu/research/conducting_research/standards/cdwa/cdwalite">
    <cdwalite:termMaterialsTech>granite</cdwalite:termMaterialsTech>
  </cdwalite:indexingMaterialsTechSet>
</mods:extension>
```

### cdwalite:styleWrap
`styleWrap` is a wrapper element containing a single `cdwalite:style` element. Multiple styles will appear in separate extensions. This extension only occurs in JSTOR Forum records.

Example:

``` xml
<mods:extension>
  <cdwalite:styleWrap xmlns:cdwalite="http://www.getty.edu/research/conducting_research/standards/cdwa/cdwalite">
    <cdwalite:style>New Kingdom</cdwalite:style>
  </cdwalite:styleWrap>
</mods:extension>
```

### DRSMetadata 
The DRSMetadata extension includes a subset of administrative and technical metadata copied from the Harvard Digital Repository Service (DRS) to facilitate discovery and use of digital content available from the DRS.

<!-- Add table block for DRSMetadata wrapper -->

| Element | `inDRS` |
|:---|:---|
| Description | A flag indicating that there is digital content in the DRS associated with this record. |
| Attributes | None |
| Content | True | 
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | The element exists to facilitate searching and faceting. Only `inDRS="true"` is explicit in the metadata. Any record lacking a DRSMetadata extension will be recorded as `inDRS=“false”` in the LibraryCloud Item API, and there will be no DRSMetadata extension in the record. |
| Example | `<HarvardDRS:inDRS>true</HarvardDRS:inDRS> ` | 

| Element | `accessFlag` |
|:---|:---|
| Description | A code indicating whether the DRS digital content is accessible to the public or is restricted to Harvard affiliates. |
| Attributes | None |
| Content | Controlled values: <ul><li>`P` (public)</li><li>`R` (restricted)</li></ul> |
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | The value applies to a file in the DRS if the URN in the LibraryCloud record resolves to a specific file.  If the URN resolves to a multifile object, the accessFlag will be the least restrictive accessFlag value associated with any deliverable file in the object.  |
| Example | `<HarvardDRS:accessFlag>P</HarvardDRS:accessFlag>` | 

| Element | `contentModel` |
|:---|:---|
| Description | An indication of type and structure of the digital object in the DRS. |
| Attributes | None |
| Content | Controlled values: <ul><li>`STILL IMAGE`</li><li>`PDS DOCUMENT`</li><li>`DOCUMENT`</li><li>`AUDIO`</li><li>`TEXT`</li><li>`PDS DOCUMENT LIST`</li><li>`VIDEO`</li></ul> |
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | |
| Example | `<HarvardDRS:contentModel>P</HarvardDRS:contentModel>` | 

| Element | `uriType` |
|:---|:---|
| Description | A code for the type of service that will be used to deliver the content to the user. |
| Attributes | None |
| Content | Controlled values: <ul><li>`FDS`</li><li>`IDS`</li><li>`PDS`</li><li>`PDS_LIST`</li><li>`SDS`</li><li>`SDS_VIDEO`</li></ul> |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | Delivery service types: FDS (text documents), IDS (images), PDS (page-turned objects), PDS_LIST (list of page-turned objects), SDS (streaming audio), (SDS_VIDEO (streaming video) |
| Example | `<HarvardDRS:uriType>P</HarvardDRS:uriType>` | 

| Element | `fileDeliveryUrl` |
|:---|:---|
| Description | The persistent identifier for delivery of the DRS content. |
| Attributes | None |
| Content | |
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | This URL serves to associate a URL in descriptive record with its corresponding DRS metadata. Despite its name, it does not necessarily correspond to a delivered file. Most often it delivers content in a dedicated viewer or rendering application. |
| Example | `<HarvardDRS:fileDeliveryURL>https://nrs.harvard.edu/urn-3:FHCL:2789166</HarvardDRS:fileDeliveryURL>` | 

| Element | `ownerCode` |
|:---|:---|
| Description | A DRS code identifying the Harvard library, archive, or other repository responsible for the digital content. |
| Attributes | None |
| Content | [is therer a public code list?] |
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | This value is expanded into the human-readable text form of the unit name in the ownerCodeDisplayName element. |
| Example | `<HarvardDRS:ownerCode>FHCL.HOUGH</HarvardDRS:ownerCode>` | 

| Element | `ownerCodeDisplayName` |
|:---|:---|
| Description | The DRS name for the Harvard library, archive, or other repository responsible for the digital content. |
| Attributes | None |
| Content | A text string [is therer a public code list?] |
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | This value corresponds to the code for the unit name in the ownerCode element. |
| Example | `<HarvardDRS:ownerCodeDisplayName>Houghton Library</HarvardDRS:ownerCodeDisplayName>` | 

| Element | `metsLabel` |
|:---|:---|
| Description | A descriptive string from the METS object descriptor file in the DRS for identifying an object to a user. |
| Attributes | None |
| Content | A text string |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | |
| Example | `<HarvardDRS:metsLabel> LN 93. Derviš, Zilić. Ide Tito preko Romanije. Stolac, June 9, 1950. Albert B. Lord Collection. Milman Parry Collection of Oral Literature.</HarvardDRS:metsLabel>` | 

| Element | `lastModificationDate` |
|:---|:---|
| Description | The date and time of the most recent update to the object in the DRS. |
| Attributes | None |
| Content | ISO8601 timestamp in the form YYYY-MM-DDThh:mm:ss.SSSZ |
| Obligation | Required |
| Repeatable | No |
| Contained In | //HarvardDRS:DRSMetadata |
| Note | |
| Example | `<HarvardDRS:lastModifiedDate>2015-11-02T15:06:39.404Z</HarvardDRS:lastModifiedDate>` | 

### librarycloud Extension 
The librarycloud extension provides alternative, normalized, or user-friendly values to improve searching, faceting, or display, as well as auxiliary and administrative information. 

The elements may occur together in one librarycloud wrapper element in a single mods:extension or split across more than one mods:extension, and they may occur at any level of the hierarchy.

<!-- Add table block for librarycloud wrapper -->

| Element | `availableTo` |
|:---|:---|
| Description | A single value that represents the broadest access for any DRS content referenced by the LibraryCloud record. If any part of the DRS content is public, the value will be “Everyone”. |
| Attributes | None |
| Content | Values: <ul><li>Everyone</li><li>Harvard only</li></ul> |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud |
| Note | availableTo values are derived from HarvardDRS:accessFlag values. <ul><li>accessFlag<code>&#129130;</code>P Everyone</li><li>accessFlag<code>&#129130;</code>R Harvard only</li></ul>  Two types of content may have inaccurate values: <ol><li>Restricted images that have separate thumbnail images deposited in the DRS will appear as “Everyone”</li><li>Restricted Audio content that is accessed through a DRS playlist appears as “Everyone” because the playlist is public, even if the underlying audio files are not. </li></ol>|
| Example | `<librarycloud:availableTo>Everyone</librarycloud:availableTo>` | 

| Element | `DigitalFormats` |
|:---|:---|
| Description | DigitalFormats is a wrapper element containing one DigitalFormat element for each type of DRS content described in the LibraryCloud record. |
| Attributes | None |
| Content | Subelement: <ul><li>`DigitalFormat`</li></ul> |
| Obligation | Required |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud |
| Note | Most LibraryCloud records will contain no more than one |
| Example | See under DigitalFormat below. | 

| Element | `DigitalFormat` |
|:---|:---|
| Description | DigitalFormat contains a descriptive word or phrase for the type of DRS content described in the LibraryCloud record. The values are derived from a combination of the DRSMetadata contentModel and uriType elements. |
| Attributes | None |
| Content | Controlled values: <ul><li>Audio -- when `ContentModel=AUDIO` or (`ContentModel=TEXT` and `uriType=SDS`)</li><li>Books and documents -- when `ContentModel=DOCUMENT`, `PDS_DOCUMENT`, or `PDS_LIST_OBJECT`</li><li>Images -- when `ContentModel=STILL_IMAGE`</li><li>Videos  -- when `ContentModel=VIDEO`</li></ul> |
| Obligation | Required |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud/librarycloud:DigitalFormats |
| Note | Most LibraryCloud records will contain no more than one DigitalFormat element. |
| Example |  `<librarycloud:digitalFormats> <librarycloud:digitalFormat>Audio</librarycloud:digitalFormat> <librarycloud:digitalFormat>Books and documents</librarycloud:digitalFormat></librarycloud:digitalFormats>` |

| Element | `HarvardRepositories` |
|:---|:---|
| Description | HarvardRepositories is a wrapper element containing one HarvardRepository element for each unique repository name occurring in the LibraryCloud record. |
| Attributes | None |
| Content | Subelement: <ul><li>`HarvardRepository`</li></ul> |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud |
| Note | The form of the value in //physicalLocation[@displayLabel=”Harvard repository”] |
| Example | See under HarvardRepository below. |

| Element | `HarvardRepository` |
|:---|:---|
| Description | HarvardRepository contains the short form of the name of a Harvard repository appearing in the LibraryCloud record. Each HarvardRepository value will occur only once per record. |
| Attributes | None |
| Content | Text |
| Obligation | Required |
| Repeatable | Yes |
| Contained In | //librarycloud:HarvardRepositories |
| Note | Each unique value in //physicalLocation[@displayLabel=”Harvard repository”] will be mapped to a corresponding short form of repository name. The forms are added from the normalization file RepositoryNameMapping.xml. |
| Example | `<librarycloud:HarvardRepositories> <librarycloud:HarvardRepository>Houghton</librarycloud:HarvardRepository> <librarycloud:HarvardRepository>Widener</librarycloud:HarvardRepository> </librarycloud:HarvardRepositories>`  |

| Element | `originalDocument` |
|:---|:---|
| Description | This element contains a URL link to a downloadable copy of the source record from which the LibraryCloud record was derived. |
| Attributes | None |
| Content | URL |
| Obligation | Required |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud |
| Note | The source record referred to by the originalDocument link may already have transformed from the internal format of the source system before it reaches the LibraryCloud ingest process. More than one LibraryCloud may be derived from the same source record. See Record Splitting in the MODS Application Profile for LibraryCloud |
| Example | `<librarycloud:originalDocument> https://s3.amazonaws.com/harvard.librarycloud.marc/990014252210203941</librarycloud:originalDocument>`  |


| Element | `priorrecordids` |
|:---|:---|
| Description | Contains one or more subelements containing superseded identifiers for the record, such as those from previous generations of cataloging systems. |
| Attributes | None |
| Content | Subelement: <ul><li>`recordIdentifier`</li></ul> |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud |
| Note | |
| Example | |

| Element | `recordIdentifier` |
|:---|:---|
| Description | Contains a single superseded identifier for the record, such as the identifier from a previous generation of cataloging system. |
| Attributes | source <code>&#124;&#124;</code> MH:ALEPH |
| Content | |
| Obligation | Required when parent is present |
| Repeatable | Yes |
| Contained In | //librarycloud:priorrecordids |
| Note | |
| Example | `<librarycloud:recordIdentifier source="MH:ALEPH">001425221</librarycloud:recordIdentifier>` |

| Element | `processingDate` |
|:---|:---|
| Description | The processingDate element includes a timestamp for the date this version of the record was ingested by LibraryCloud.  The date is replaced each time an updated version of the record is processed. |
| Attributes | None |
| Content | Timestamp in the form YYYY-MM-DDTHH:mmZ |
| Obligation | Required |
| Repeatable | No |
| Contained In | //librarycloud:librarycloud |
| Note | 
There is no date in LibraryCloud to represent the first date that a record was loaded. |
| Example | `<librarycloud:processingDate>2019-04-16T05:49Z</librarycloud:processingDate>` |

### set Extension 
The set extension identifies curated collections in which the item is included, specifically collections created and maintained through Harvard’s Collection Builder service.

These sets may be available for OAI-PMH harvesting. See this [link](https://wiki.harvard.edu/confluence/display/LibraryStaffDoc/LibraryCloud+OAI-PMH+Data+Provider).

They may have dedicated exhibit sites, [e.g.](http://curiosity.lib.harvard.edu/women-working-1800-1930).

| Element | `sets` |
|:---|:---|
| Description | sets is the wrapper element containing information about each of the curated collections or sets in which the record is included. |
| Attributes | None |
| Content | Subelement: <ul><li>`set`</li></ul> |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //mods:extension |
| Note | |
| Example | `<sets:sets> <sets:set> <sets:systemId>57217</sets:systemId> <sets:setName>Women Working, 1800-1930</sets:setName> <sets:setSpec>ww</sets:setSpec> <sets:baseUrl> https://id.lib.harvard.edu/curiosity/women-working-1800-1930/45- </sets:baseUrl> </sets:set> </sets:sets>` | 

| Element | `set` |
|:---|:---|
| Description | set is a wrapper element containing information about a single curated collection. |
| Attributes | None |
| Content | Subelements: <ul><li>`systemId`</li><li>`setName`</li><li>`setSpec`</li><li>`baseUrl`</li></ul> |
| Obligation | Required when parent is present |
| Repeatable | Yes |
| Contained In | //sets:sets |
| Note | |
| Example | See sets, above. | 

| Element | `systemId` |
|:---|:---|
| Description | The identifier of the collection record in the collection database.  |
| Attributes | None |
| Content | One numeric identifier |
| Obligation | Required when parent is present |
| Repeatable | No |
| Contained In | //sets:set |
| Note | |
| Example | `<sets:systemId>57218</sets:systemId>` | 

| Element | `setName` |
|:---|:---|
| Description | A human-readable string naming the set or collection.  |
| Attributes | None |
| Content | Text string |
| Obligation | Required when parent is present |
| Repeatable | No |
| Contained In | //sets:set |
| Note | This is the same as the setName in [OAI-PMH](http://www.openarchives.org/OAI/openarchivesprotocol.html) |
| Example | `<sets:setName>Women Working, 1800-1930</sets:setName>` | 

| Element | `setSpec` |
|:---|:---|
| Description | A unique identifier for the set in the context of the LibraryCloud OAI-PMH Data Provider.  |
| Attributes | None |
| Content | Text string |
| Obligation | Required when parent is present |
| Repeatable | No |
| Contained In | //sets:set |
| Note | This is the same as the setSpec in [OAI-PMH](http://www.openarchives.org/OAI/openarchivesprotocol.html) |
| Example | `<sets:setName>Women Working, 1800-1930</sets:setName>` | 

| Element | `baseUrl` |
|:---|:---|
| Description | URL used to construct item level object-in-context links for records in the set or collection  |
| Attributes | None |
| Content | URL |
| Obligation | Optional |
| Repeatable | No |
| Contained In | //sets:set |
| Note | baseUrl will only be present if there is a public exhibit or site for the collection. |
| Example | `<sets:baseUrl> https://id.lib.harvard.edu/curiosity/women-working-1800-1930/45- </sets:baseUrl>` | 