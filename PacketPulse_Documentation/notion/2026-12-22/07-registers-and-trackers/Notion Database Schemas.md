# Notion database schemas — 22 December 2026

## Document Hub
Data source: `collection://2a8520a4-e113-804a-81a5-000b62b417c0`

```text
<data-source url="collection://2a8520a4-e113-804a-81a5-000b62b417c0">
The title of this Data Source is: PacketPulse — Document Hub
The description of this Data Source is: Registry of PacketPulse documents and their lifecycle. Documentation Home is the curated index; this database tracks canonical and historical document pages. Keep content in each page's canonical home and use links rather than duplicating it.

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"default_page_template":"https://app.notion.com/p/2a8520a4e1138005b1d8eff2baf00ae1","icon":"/icons/document_red.svg","name":"PacketPulse — Document Hub","schema":{"Category":{"name":"Category","options":[{"color":"yellow","name":"Proposal"},{"color":"blue","name":"Notes"},{"color":"orange","name":"Strategy doc"},{"color":"red","name":"Planning"}],"type":"multi_select"},"Created by":{"name":"Created by","type":"created_by"},"Created time":{"name":"Created time","type":"created_time"},"Doc name":{"name":"Doc name","type":"title"},"Last edited by":{"name":"Last edited by","type":"last_edited_by"},"Last updated time":{"name":"Last updated time","type":"last_edited_time"},"Status":{"description":"Lifecycle status of this document in the PacketPulse documentation set","name":"Status","options":[{"color":"green","name":"Active"},{"color":"gray","name":"Historical"},{"color":"orange","name":"Superseded"},{"color":"red","name":"Archived"}],"type":"select"}},"url":"collection://2a8520a4-e113-804a-81a5-000b62b417c0"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://2a8520a4-e113-804a-81a5-000b62b417c0" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Created by" TEXT,
	"Last edited by" TEXT,
	"Status" TEXT, -- one of ["Active", "Historical", "Superseded", "Archived"]
	"Created time" TEXT NOT NULL, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Last updated time" TEXT NOT NULL, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was last edited.
	"Category" TEXT, -- JSON array with zero or more of ["Proposal", "Notes", "Strategy doc", "Planning"]
	"Doc name" TEXT
)
</sqlite-table>

<page-layout>
{"main":[{"type":"cover"},{"type":"title","pinnedProperties":["Category","Created by"]},{"type":"discussions"},{"type":"editor"}],"sidebar":[{"type":"properties"}]}
</page-layout>
</data-source>
```

## Documentation Readiness & Decision Tracker
Data source: `collection://42d520a4-e113-8104-bca9-000b5a64ea79`

```text
<data-source url="collection://42d520a4-e113-8104-bca9-000b5a64ea79">
The title of this Data Source is: PacketPulse 2.0 — Documentation Readiness & Decision Tracker
The description of this Data Source is: Working checklist for PacketPulse 2.0 documentation readiness. Tracks owner decisions, developer assessments, documentation gaps, approvals and validation evidence. Statuses must not conflate owner approval with implementation or security validation; recommendations remain unapproved until explicitly accepted.

Here is the database's configurable state:
Properties with `readOnly: true` are synced or system-managed. Do not try to update their values with page update tools.
<data-source-state>
{"name":"PacketPulse 2.0 — Documentation Readiness & Decision Tracker","schema":{"Assignee":{"name":"Assignee","type":"person"},"Due Date":{"name":"Due Date","querySqlColumns":{"columns":[{"name":"date:Due Date:start","sqlType":"TEXT"},{"name":"date:Due Date:end","sqlType":"TEXT"},{"name":"date:Due Date:is_datetime","sqlType":"INTEGER"}],"usage":"For connections.notion.querySql. Main schema name not queryable."},"type":"date"},"Evidence / Update":{"name":"Evidence / Update","type":"text"},"Owner Approval Required":{"name":"Owner Approval Required","type":"checkbox"},"Primary Source":{"name":"Primary Source","type":"url"},"Priority":{"name":"Priority","options":[{"color":"red","name":"Critical"},{"color":"orange","name":"High"},{"color":"yellow","name":"Medium"},{"color":"gray","name":"Low"}],"type":"select"},"Requirement / Reference":{"name":"Requirement / Reference","type":"text"},"Status":{"defaultOption":"Not Started","groups":{"complete":[{"color":"green","name":"Done"}],"in_progress":[{"color":"blue","name":"In Progress"},{"color":"yellow","name":"Ready for Validation"}],"to_do":[{"color":"gray","name":"Not Started"},{"color":"orange","name":"Waiting for Owner"},{"color":"purple","name":"Waiting for Developer"}]},"name":"Status","type":"status"},"Task":{"name":"Task","type":"title"},"Task Type":{"name":"Task Type","options":[{"color":"orange","name":"Owner Decision"},{"color":"purple","name":"Developer Assessment"},{"color":"blue","name":"Validation"},{"color":"yellow","name":"Documentation Gap"},{"color":"red","name":"Approval"},{"color":"gray","name":"Owner Admin"}],"type":"select"},"Workstream":{"name":"Workstream","options":[{"color":"blue","name":"RMP-09"},{"color":"blue","name":"RMP-11"},{"color":"blue","name":"RMP-12"},{"color":"purple","name":"RMP-03"},{"color":"green","name":"Design System"},{"color":"orange","name":"Product & Governance"},{"color":"yellow","name":"Architecture & Documentation"},{"color":"gray","name":"Delivery & Handoff"}],"type":"select"}},"url":"collection://42d520a4-e113-8104-bca9-000b5a64ea79"}
</data-source-state>

Here is the SQLite table definition for this data source.
<sqlite-table>
CREATE TABLE IF NOT EXISTS "collection://42d520a4-e113-8104-bca9-000b5a64ea79" (
	url TEXT UNIQUE,
	createdTime TEXT, -- ISO-8601 datetime string, automatically set. This is the canonical time for when the page was created.
	"Task Type" TEXT, -- one of ["Owner Decision", "Developer Assessment", "Validation", "Documentation Gap", "Approval", "Owner Admin"]
	"Workstream" TEXT, -- one of ["RMP-09", "RMP-11", "RMP-12", "RMP-03", "Design System", "Product & Governance", "Architecture & Documentation", "Delivery & Handoff"]
	"Status" TEXT, -- one of ["Not Started", "In Progress", "Waiting for Owner", "Waiting for Developer", "Ready for Validation", "Done"] Default: "Not Started".
	"Requirement / Reference" TEXT,
	"Primary Source" TEXT,
	"Assignee" TEXT, -- JSON array of zero or more user URLs
	"Owner Approval Required" TEXT, -- "__YES__" = true, "__NO__" = false, NULL defaults to false
	"date:Due Date:start" TEXT, -- ISO-8601 date or datetime string. Use the expanded property (date:<column_name>:start) to set this value.
	"date:Due Date:end" TEXT, -- ISO-8601 date or datetime string, can be empty. Must be NULL if the date is a single date, and must be present if the date is a range. Use the expanded property (date:<column_name>:end) to set this value.
	"date:Due Date:is_datetime" INTEGER, -- 1 if the date is a datetime, 0 if it is a date, NULL defaults to 0. Use the expanded property (date:<column_name>:is_datetime) to set this value.
	"Priority" TEXT, -- one of ["Critical", "High", "Medium", "Low"]
	"Evidence / Update" TEXT,
	"Task" TEXT
)
</sqlite-table>
</data-source>
```
