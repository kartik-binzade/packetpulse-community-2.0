<!-- Notion snapshot | source_id: 43b520a4-e113-812a-9204-ed996ad42d3d | source_url: https://app.notion.com/p/43b520a4e113812a9204ed996ad42d3d?pvs=204 | last_edited: 2026-12-19T09:38:57.149Z | retrieved: 2026-12-22 | verification: unverified -->

Here is the result of "fetch" for the Page with URL https://app.notion.com/p/43b520a4e113812a9204ed996ad42d3d as of 2026-12-19T09:38:57.164Z:
<page url="https://app.notion.com/p/43b520a4e113812a9204ed996ad42d3d">
<ancestor-path>
<parent-data-source url="collection://2a8520a4-e113-804a-81a5-000b62b417c0" name="PacketPulse — Document Hub"/>
<ancestor-2-database url="https://app.notion.com/p/2a8520a4e11380309eccd38905227b7a" title=""/>
</ancestor-path>
<properties>
{"Category":["Strategy doc"],"Created by":"user://2a8d872b-594c-811d-b559-00022e65742c","Created time":"2026-12-19T09:38:57.149Z","Doc name":"PacketPulse 2.0 — Creative UX, Visual Identity & Content Direction","Last edited by":"user://2a8d872b-594c-811d-b559-00022e65742c","Last updated time":"2026-12-19T09:38:57.149Z","Status":"Active","url":"https://app.notion.com/p/43b520a4e113812a9204ed996ad42d3d"}
</properties>
<iconMetadata>null</iconMetadata>
<content>
Supporting creative brief for PacketPulse's approved visual identity and UX/content direction. This is a subordinate working reference, not governing policy. It does not override the active Design System Laws, applied design-system specification, Product Guide, canonical User Flows or relevant RMPs.

Git source: [Creative UX, Visual Identity & Content Direction](https://github.com/kartik-binzade/packetpulse-community-2.0/blob/main/PacketPulse_Documentation/docs/creative-direction/creative-ux-visual-identity-content-direction.md)
</content>
</page>

<parent-data-source-schema url="collection://2a8520a4-e113-804a-81a5-000b62b417c0">
The SQLite table definition for this page's parent data source. Use these column names and option values to set this page's properties, create sibling pages, or query the data source.
Rows mode can also query it: it takes structured filters and sorts, returns up to 100 rows, and keeps mentions, links, and formatting in property values.
These columns are read-only, so don't set them: "Created by", "Last edited by", "Created time", "Last updated time".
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
</parent-data-source-schema>