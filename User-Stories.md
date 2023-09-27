# Introduction

User stories assist the development process by describing how a given **user persona** wants to use the system to fulfill a **functional need**.

Each persona represents a type of user, and is given a name — for example, "Kathryn, a program director at a foundation". Stories are written in the format "As [persona], I want to [perform task], so that I can [achieve something]." Where the reason is self-evident, it can be omitted. Some stories have embedded conditions, such as "As [persona], when I am [condition], I want to…"

**Stories are not development tasks.** They are expressions of user intent that guide and inform developers. While some may be fulfilled by a single, specific task, most will be fulfilled by multiple tasks and stages. Some may even represent ongoing concerns that can't "completed", such as "I want to ensure our data is kept secure."

The development team tracks the stories as [issues on the `meta` repository labeled "User Story"](https://github.com/PhilanthropyDataCommons/meta/issues?q=is%3Aopen+is%3Aissue+label%3A%22User+Story%22) and manages them via [a GitHub Project called "User Stories"](https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/1). You can discuss individual stories on their respective issue pages.

**This document is a snapshot of the stories as they existed at the time the snapshot was taken.** We recommend you use [the project page](https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/1) to explore the stories in detail, because besides being the most up-to-date, you can do neat things like sort, filter, or group by various attributes. In particular, it's useful to see the stories grouped by [persona](https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/2) or [SOW line item](https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/3).

- All user stories: https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/1
- Grouped by **persona**: https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/2
- Grouped by **SOW line item**: https://github.com/orgs/PhilanthropyDataCommons/projects/4/views/3

# User Personae

| Persona | Description |
| :------ | :---------- |
| Indy | Integration developer, e.g. GMS, data aggregator, or strongly-technical foundation |
| Nina | Executive at a changemaker |
| Grace | Grant manager for a changemaker |
| Kathryn | Program director at a foundation |
| Addy | Donor advisor |
| Marty | IT staff at a foundation (e.g., MacArthur) |
| Fraz | Moderator / data admin of PDC |
| JD | Developer / maintainer / sysadmin of the PDC |
| Rita | Researcher |

# User Stories

| Story | Issue | Phase | Phase 2 SOW Line Item |
| :---- | :---- | :---- | :-------------------- |
| As an anonymous user, I would like to sign up for basic user access to the PDC without an invitation or requesting approval. | [#86](https://github.com/PhilanthropyDataCommons/meta/issues/86) | Future Phase |  |
| As Nina, while not yet registered, I would like to see if my organization is in the PDC by searching common non-private fields (e.g., EIN, organization name, more TBD). | [#7](https://github.com/PhilanthropyDataCommons/meta/issues/7) | Phase 2 | 1. Access control  |
| As Nina, while not yet registered, I would like to begin my PDC registration journey by "claiming" an organization that I find and entering my email address to request an account. | [#8](https://github.com/PhilanthropyDataCommons/meta/issues/8) | Phase 2 | 5. Self-service user management  |
| As Nina, while registered but not linked to an org, I want to see basic data in the PDC about all organizations. | [#10](https://github.com/PhilanthropyDataCommons/meta/issues/10) | Phase 2 | 1. Access control  |
| As Nina, while registered but not linked to an org, I want to claim an organization as "mine". | [#11](https://github.com/PhilanthropyDataCommons/meta/issues/11) | Phase 2 | 5. Self-service user management  |
| As Nina, I want to see all data the PDC has about my organization. | [#14](https://github.com/PhilanthropyDataCommons/meta/issues/14) | Phase 2 | 1. Access control  |
| As Nina, I want to see all my proposals. | [#15](https://github.com/PhilanthropyDataCommons/meta/issues/15) | Phase 2 | 1. Access control  |
| As Nina, I want to correct my organization-level data. | [#27](https://github.com/PhilanthropyDataCommons/meta/issues/27) | Phase 2 | 4. Data entry  |
| As Nina, I want to delete my organization-level data in a way that does not wipe out history. | [#28](https://github.com/PhilanthropyDataCommons/meta/issues/28) | Phase 2 | 4. Data entry  |
| As Nina, I would like my organization/proposals to be distinct from related parent/sibling organizations that share the same EIN. | [#48](https://github.com/PhilanthropyDataCommons/meta/issues/48) | Phase 2 | 6. Data modeling  |
| As Nina, I would like to invite Grace to join my organization. | [#36](https://github.com/PhilanthropyDataCommons/meta/issues/36) | Phase 2 | 5. Self-service user management  |
| As Nina, having invited Grace, if she is currently registered, I would like her to receive an invitation link that allows her to join the organization. | [#38](https://github.com/PhilanthropyDataCommons/meta/issues/38) | Phase 2 | 5. Self-service user management  |
| As Nina, having invited Grace, if she is not currently registered, I would like her to receive an invitation link that allows her to register. | [#37](https://github.com/PhilanthropyDataCommons/meta/issues/37) | Phase 2 | 5. Self-service user management  |
| As Nina, I would like to see the status of this invitation. | [#39](https://github.com/PhilanthropyDataCommons/meta/issues/39) | Phase 2 | 5. Self-service user management  |
| As Nina, I would like to promote Grace from a member to an admin within my organization. | [#40](https://github.com/PhilanthropyDataCommons/meta/issues/40) | Phase 2 | 5. Self-service user management  |
| As Nina, I would like to demote Grace from an admin to a member within my organization. | [#41](https://github.com/PhilanthropyDataCommons/meta/issues/41) | Phase 2 | 5. Self-service user management  |
| As Nina, I would like to remove Grace from my organization. | [#42](https://github.com/PhilanthropyDataCommons/meta/issues/42) | Phase 2 | 5. Self-service user management  |
| As Nina, having received Grace's claim of connection to my organization, I want certainty that I know Grace so that I can evaluate the request. | [#18](https://github.com/PhilanthropyDataCommons/meta/issues/18) | Phase 2 | 5. Self-service user management  |
| As Nina, having evaluated Grace's claim of connection to my organization, I would like to approve or deny this request. | [#19](https://github.com/PhilanthropyDataCommons/meta/issues/19) | Phase 2 | 5. Self-service user management  |
| As Nina, having denied Grace's claim of connection to my organization, I don't want Grace to be able to repeat it. | [#20](https://github.com/PhilanthropyDataCommons/meta/issues/20) | Phase 2 | 5. Self-service user management  |
| As Nina, I would like to be able to download the files attached to my organization or proposals. | [#51](https://github.com/PhilanthropyDataCommons/meta/issues/51) | Phase 2 | 6. Data modeling  |
| As Nina, I want to be notified if data about my organization/proposals is added or changed. | [#99](https://github.com/PhilanthropyDataCommons/meta/issues/99) | Future Phase |  |
| As Nina, I want to redact data that relates to my organization in such a way that even the history is lost. | [#104](https://github.com/PhilanthropyDataCommons/meta/issues/104) | Future Phase |  |
| As Nina, I want to set a global policy about whether my data is ever included in the PDC. | [#100](https://github.com/PhilanthropyDataCommons/meta/issues/100) | Future Phase |  |
| As Nina, I want to set rules that govern the circumstances/instances in which my data is included in the PDC. | [#101](https://github.com/PhilanthropyDataCommons/meta/issues/101) | Future Phase |  |
| As Nina, I want to decide on a case-by-case basis the circumstances/instances in which my data is included in the PDC. | [#102](https://github.com/PhilanthropyDataCommons/meta/issues/102) | Future Phase |  |
| As Nina, I want to control sharing/visibility of my data within the PDC. | [#103](https://github.com/PhilanthropyDataCommons/meta/issues/103) | Future Phase |  |
| As Grace, while registered but not linked to an org, I want to see basic data in the PDC about all organizations. | [#16](https://github.com/PhilanthropyDataCommons/meta/issues/16) | Phase 2 | 1. Access control  |
| As Grace, while registered but not linked to an org, I want to claim an organization as "mine". | [#17](https://github.com/PhilanthropyDataCommons/meta/issues/17) | Phase 2 | 5. Self-service user management  |
| As Grace, I would like to be a member of multiple organizations simultaneously. | [#47](https://github.com/PhilanthropyDataCommons/meta/issues/47) | Phase 2 | 5. Self-service user management  |
| As Grace, having received Nina's invitation but not yet being registered in the PDC, I would like to register and accept this invitation to join the organization. | [#43](https://github.com/PhilanthropyDataCommons/meta/issues/43) | Phase 2 | 5. Self-service user management  |
| As Grace, having received Nina's invitation but not yet being registered in the PDC, I would like to register for the PDC but then reject this invitation. | [#45](https://github.com/PhilanthropyDataCommons/meta/issues/45) | Phase 2 | 5. Self-service user management  |
| As Grace, having received Nina's invitation but not yet being registered in the PDC, I would like to ignore or reject this invitation. | [#44](https://github.com/PhilanthropyDataCommons/meta/issues/44) | Phase 2 | 5. Self-service user management  |
| As Grace, having received Nina's invitation and already being registered in the PDC, I would like to accept, ignore, or reject this invitation to join the organization. | [#46](https://github.com/PhilanthropyDataCommons/meta/issues/46) | Phase 2 | 5. Self-service user management  |
| As Grace, I want to find new opportunities that match existing proposals I have submitted. | [#107](https://github.com/PhilanthropyDataCommons/meta/issues/107) | Future Phase |  |
| As Grace, I want to find proposals similar to mine so that I can compare outcomes. | [#106](https://github.com/PhilanthropyDataCommons/meta/issues/106) | Future Phase |  |
| As Grace, I want to see information about organizations that have been funded, so I can evaluate it for new grants. | [#108](https://github.com/PhilanthropyDataCommons/meta/issues/108) | Future Phase |  |
| As Grace, when creating a new proposal, I want any relevant data that I've previously entered elsewhere to prepopulate. | [#105](https://github.com/PhilanthropyDataCommons/meta/issues/105) | Future Phase |  |
| As Indy, having never used the PDC, I want to evaluate the complexity of doing so. | [#21](https://github.com/PhilanthropyDataCommons/meta/issues/21) | Phase 2 | 2. Data sources  |
| As Indy, I want to know how to add data to the PDC (SDK, documentation, base fields, etc.). | [#22](https://github.com/PhilanthropyDataCommons/meta/issues/22) | Phase 2 | 2. Data sources  |
| As Indy, I want to run my own development instance of the PDC using entirely free and open source software. | [#68](https://github.com/PhilanthropyDataCommons/meta/issues/68) | Phase 2 | 11. Technical partnerships  |
| As Indy, I want access to a sandbox version of the PDC so I can test my integration without running my own development instance. | [#69](https://github.com/PhilanthropyDataCommons/meta/issues/69) | Phase 2 | 11. Technical partnerships  |
| As Indy, I want my authorization keys to use a stable client secret that doesn't change (except in exceptional circumstances). | [#67](https://github.com/PhilanthropyDataCommons/meta/issues/67) | Phase 2 | 11. Technical partnerships  |
| As Indy, I want to know if my interaction with the PDC succeeded or failed. | [#81](https://github.com/PhilanthropyDataCommons/meta/issues/81) | Base Functionality |  |
| As Indy, when my interaction with the PDC fails, I want to know why it failed and how to resolve the failure. | [#82](https://github.com/PhilanthropyDataCommons/meta/issues/82) | Base Functionality |  |
| As Indy, I want the PDC API to be documented. | [#64](https://github.com/PhilanthropyDataCommons/meta/issues/64) | Phase 2 | 11. Technical partnerships  |
| As Indy, I want the API to communicate breaking changes so I can adapt to them. | [#125](https://github.com/PhilanthropyDataCommons/meta/issues/125) | Phase 2 | 11. Technical partnerships  |
| As Indy, I want an SDK for managing my interaction with the PDC API. | [#23](https://github.com/PhilanthropyDataCommons/meta/issues/23) | Phase 2 | 3. SDK  |
| As Indy, I want the SDK to be available in JavaScript/TypeScript. | [#25](https://github.com/PhilanthropyDataCommons/meta/issues/25) | Phase 2 | 3. SDK  |
| As Indy, I want the SDK to be available in Python. | [#24](https://github.com/PhilanthropyDataCommons/meta/issues/24) | Phase 2 | 3. SDK  |
| As Indy, I want to know how to use the SDK (install instructions, documentation, etc.). | [#26](https://github.com/PhilanthropyDataCommons/meta/issues/26) | Phase 2 | 3. SDK  |
| As Indy, I want the SDK to adhere to https://semver.org/ so that I can be confident my integration will not break unexpectedly due to changes. | [#66](https://github.com/PhilanthropyDataCommons/meta/issues/66) | Phase 2 | 11. Technical partnerships  |
| As Indy, I would like to be able to modify any organization data. | [#78](https://github.com/PhilanthropyDataCommons/meta/issues/78) | Phase 2 | 1. Access control  |
| As Indy, I would like to be able to modify any proposal data. | [#79](https://github.com/PhilanthropyDataCommons/meta/issues/79) | Phase 2 | 1. Access control  |
| As Indy, I want to get the list of current base fields. | [#83](https://github.com/PhilanthropyDataCommons/meta/issues/83) | Phase 2 |  |
| As Indy, I want the base fields to have clear names and descriptions so I can map data effectively. | [#31](https://github.com/PhilanthropyDataCommons/meta/issues/31) | Phase 2 | 4. Data entry  |
| As Indy, I want to be notified in advance of any expected PDC downtime. | [#70](https://github.com/PhilanthropyDataCommons/meta/issues/70) | Phase 2 | 12. Hosting/maintenance  |
| As Indy, I want the option of having the PDC help me clean up data I am submitting. | [#56](https://github.com/PhilanthropyDataCommons/meta/issues/56) | Phase 2 | 8. Data validation  |
| As Indy, I want to bulk-upload a spreadsheet of data into the PDC. | [#29](https://github.com/PhilanthropyDataCommons/meta/issues/29) | Phase 2 | 4. Data entry  |
| As Indy, I want to map my fields to the base fields using a form-like interface. | [#30](https://github.com/PhilanthropyDataCommons/meta/issues/30) | Phase 2 | 4. Data entry  |
| As Indy, I would like the base field documentation to tell me the valid/preferred format for each field. | [#54](https://github.com/PhilanthropyDataCommons/meta/issues/54) | Phase 2 | 8. Data validation  |
| As Indy, I would like the PDC to inform me if the data I am submitting is poorly-formatted. | [#55](https://github.com/PhilanthropyDataCommons/meta/issues/55) | Phase 2 | 8. Data validation  |
| As Indy, I would like to include attached files (e.g., PDFs) as data. | [#49](https://github.com/PhilanthropyDataCommons/meta/issues/49) | Phase 2 | 6. Data modeling  |
| As Indy, I would like to be able to invite new users with permissions up to and including global writing. | [#80](https://github.com/PhilanthropyDataCommons/meta/issues/80) | Phase 2 | 5. Self-service user management  |
| As Indy, when running my own development instance of the PDC, I want to update my instance with the current base fields from the production PDC. | [#92](https://github.com/PhilanthropyDataCommons/meta/issues/92) | Future Phase |  |
| As Indy, when my users update data in my system, I want to push those updates to the PDC. | [#90](https://github.com/PhilanthropyDataCommons/meta/issues/90) | Future Phase |  |
| As Indy, I want to know when the data I'm submitting to the PDC contradicts data already in the PDC. | [#87](https://github.com/PhilanthropyDataCommons/meta/issues/87) | Future Phase |  |
| As Indy, I want to passively receive updates (i.e., pushed to me) when data associated with a proposal or organization has changed within the PDC. | [#88](https://github.com/PhilanthropyDataCommons/meta/issues/88) | Future Phase |  |
| As Indy, when my users have preexisting data in the PDC, I want to prepopulate my forms with the relevant data from the PDC. | [#89](https://github.com/PhilanthropyDataCommons/meta/issues/89) | Future Phase |  |
| As Indy, when sending data to the PDC, I want to respect any data-use permissions that changemakers have set within the PDC. | [#91](https://github.com/PhilanthropyDataCommons/meta/issues/91) | Future Phase |  |
| As Fraz, I want to make sure incoming data is being effectively mapped to the correct fields (existing or new). | [#84](https://github.com/PhilanthropyDataCommons/meta/issues/84) | Base Functionality |  |
| As Fraz, I want to see a global list of currently-registered users. | [#32](https://github.com/PhilanthropyDataCommons/meta/issues/32) | Phase 2 | 5. Self-service user management  |
| As Fraz, I want to create a new user. | [#33](https://github.com/PhilanthropyDataCommons/meta/issues/33) | Phase 2 | 5. Self-service user management  |
| As Fraz, I want to modify a user's permissions. | [#34](https://github.com/PhilanthropyDataCommons/meta/issues/34) | Phase 2 | 5. Self-service user management  |
| As Fraz, I want to revoke a user's access to the PDC. | [#35](https://github.com/PhilanthropyDataCommons/meta/issues/35) | Phase 2 | 5. Self-service user management  |
| As Fraz, I want to provide accurate base field descriptions so that users adding data will be able to do so effectively. | [#85](https://github.com/PhilanthropyDataCommons/meta/issues/85) | Phase 2 |  |
| As Fraz, I want to make sure new base fields meet quality standards and avoid redundancy with existing base fields. | [#93](https://github.com/PhilanthropyDataCommons/meta/issues/93) | Future Phase |  |
| As Fraz, I would like the data in the PDC to be stored in a correct and predictable format. | [#52](https://github.com/PhilanthropyDataCommons/meta/issues/52) | Phase 2 | 8. Data validation  |
| As Fraz, I would like the PDC to display data on the front end (and in the API) in a correct and predictable format. (E.g., phone numbers, tax IDs, URLs). | [#53](https://github.com/PhilanthropyDataCommons/meta/issues/53) | Phase 2 | 8. Data validation  |
| As Fraz, I want to be able to see the original data as sent to the PDC prior to any cleaning/reformatting. | [#57](https://github.com/PhilanthropyDataCommons/meta/issues/57) | Phase 2 | 8. Data validation  |
| As Fraz, I would like organizations and proposals to effectively be treated as distinct entities in practical ways. | [#123](https://github.com/PhilanthropyDataCommons/meta/issues/123) | Phase 2 | 6. Data modeling  |
| As Fraz, having received Nina's registration request, I would like to create a user account for her and attach her to the organization she claimed. | [#9](https://github.com/PhilanthropyDataCommons/meta/issues/9) | Phase 2 | 5. Self-service user management  |
| As Fraz, having received Nina's claim of connection to an organization, I want certainty that she is currently affiliated with the organization so I can evaluate it. | [#12](https://github.com/PhilanthropyDataCommons/meta/issues/12) | Phase 2 | 5. Self-service user management  |
| As Fraz, having evaluated Nina's claim of connection to an organization, I want to approve or deny it. | [#13](https://github.com/PhilanthropyDataCommons/meta/issues/13) | Phase 2 | 5. Self-service user management  |
| As Fraz, I do not want to enable "contact abuse" by allowing users to repeatedly perform actions that make contact with other users. | [#61](https://github.com/PhilanthropyDataCommons/meta/issues/61) | Phase 2 | 9. Data safety/ethics  |
| As Fraz, I do not want to leak any user's PDC registration status to other users, e.g. during the invitation process. | [#60](https://github.com/PhilanthropyDataCommons/meta/issues/60) | Phase 2 | 9. Data safety/ethics  |
| As Fraz, I want user-related actions (invitations, approvals, denials, acceptance, rejection) to be logged so we can inspect them for auditing. | [#62](https://github.com/PhilanthropyDataCommons/meta/issues/62) | Phase 2 | 9. Data safety/ethics  |
| As Fraz, I want to ensure the PDC does not leak sensitive information. | [#59](https://github.com/PhilanthropyDataCommons/meta/issues/59) | Phase 2 | 9. Data safety/ethics  |
| As Fraz, I want to ensure the PDC does not store or display harmful information. | [#58](https://github.com/PhilanthropyDataCommons/meta/issues/58) | Phase 2 | 9. Data safety/ethics  |
| As Fraz, I want to ensure we are in compliance with laws and regulations (such as GDPR). | [#63](https://github.com/PhilanthropyDataCommons/meta/issues/63) | Phase 2 | 10. Legal/compliance  |
| As Fraz, I want to help users reset their passwords to regain access to the PDC. | [#94](https://github.com/PhilanthropyDataCommons/meta/issues/94) | Future Phase |  |
| As Fraz, I want to see who is accessing what data in the PDC. | [#96](https://github.com/PhilanthropyDataCommons/meta/issues/96) | Future Phase |  |
| As Fraz, I want to see who is responsible for data in the PDC. | [#97](https://github.com/PhilanthropyDataCommons/meta/issues/97) | Future Phase |  |
| As Fraz, I want to send communication to all users of the PDC. | [#95](https://github.com/PhilanthropyDataCommons/meta/issues/95) | Future Phase |  |
| As JD, I want a QA version of the PDC to test changes before deploying them to production. | [#74](https://github.com/PhilanthropyDataCommons/meta/issues/74) | Phase 2 | 12. Hosting/maintenance  |
| As JD, I want to monitor the status/uptime of the PDC. | [#72](https://github.com/PhilanthropyDataCommons/meta/issues/72) | Phase 2 | 12. Hosting/maintenance  |
| As JD, I want to be immediately notified of any PDC outages. | [#73](https://github.com/PhilanthropyDataCommons/meta/issues/73) | Phase 2 | 12. Hosting/maintenance  |
| As JD, I want to notify users/integrators of any expected PDC downtime. | [#71](https://github.com/PhilanthropyDataCommons/meta/issues/71) | Phase 2 | 12. Hosting/maintenance  |
| As JD, I want to notify integrators of expected changes to the SDK or API. | [#124](https://github.com/PhilanthropyDataCommons/meta/issues/124) | Phase 2 | 12. Hosting/maintenance  |
| As JD, I would like files used for bulk-upload to be preserved in their original format for auditing and inspection. | [#50](https://github.com/PhilanthropyDataCommons/meta/issues/50) | Phase 2 | 6. Data modeling  |
| As JD, I want to know when there are suspicious usage patterns of the PDC. | [#98](https://github.com/PhilanthropyDataCommons/meta/issues/98) | Future Phase |  |
| As Kathryn, I would like to be able to see complete organization data for all organizations. | [#75](https://github.com/PhilanthropyDataCommons/meta/issues/75) | Phase 2 | 1. Access control  |
| As Kathryn, I would like to be able to see complete proposal data for all organizations. | [#76](https://github.com/PhilanthropyDataCommons/meta/issues/76) | Phase 2 | 1. Access control  |
| As Kathryn, I would like to be able to invite new users with permissions up to and including global reading. | [#77](https://github.com/PhilanthropyDataCommons/meta/issues/77) | Phase 2 | 5. Self-service user management  |
| As Kathryn, I want to see my opportunities in the PDC. | [#114](https://github.com/PhilanthropyDataCommons/meta/issues/114) | Future Phase |  |
| As Kathryn, I want to add a new opportunity to the PDC. | [#115](https://github.com/PhilanthropyDataCommons/meta/issues/115) | Future Phase |  |
| As Kathryn, I want to design the application form that changemakers must use for applying for opportunities. | [#116](https://github.com/PhilanthropyDataCommons/meta/issues/116) | Future Phase |  |
| As Kathryn, I want to modify the application form over time. | [#117](https://github.com/PhilanthropyDataCommons/meta/issues/117) | Future Phase |  |
| As Addy, I want to know how far these proposals have gotten (their outcome). | [#121](https://github.com/PhilanthropyDataCommons/meta/issues/121) | Future Phase |  |
| As Addy, I want to know what opportunities already exist in the PDC. | [#118](https://github.com/PhilanthropyDataCommons/meta/issues/118) | Future Phase |  |
| As Addy, I want to search for changemakers that have submitted proposals in specific areas (topical, geographic, demographic). | [#120](https://github.com/PhilanthropyDataCommons/meta/issues/120) | Future Phase |  |
| As Addy, I want to see proposals that have been submitted to select opportunities. | [#119](https://github.com/PhilanthropyDataCommons/meta/issues/119) | Future Phase |  |
| As Addy, I want to see what changemakers are working with each other (networks) | [#122](https://github.com/PhilanthropyDataCommons/meta/issues/122) | Future Phase |  |
| As Rita, I want to filter and collate proposals by a variety of attributes so I can analyze and visualize them. | [#111](https://github.com/PhilanthropyDataCommons/meta/issues/111) | Future Phase | |
| As Rita, I want to download a subset of the PDC data set (to which I have access) to perform my own offline analysis. | [#112](https://github.com/PhilanthropyDataCommons/meta/issues/112) | Future Phase |  |
| As Rita, I want to download the entire PDC data set (to which I have access) to perform my own offline analysis. | [#113](https://github.com/PhilanthropyDataCommons/meta/issues/113) | Future Phase |  |
| As Marty, I want evidence that PDC data is secure and only accessibile by authorized people or machines, for auditing and compliance purposes. | [#109](https://github.com/PhilanthropyDataCommons/meta/issues/109) | Future Phase |  |
| As Marty, I want to grant people access to the PDC using my existing SSO/authentication platform. | [#110](https://github.com/PhilanthropyDataCommons/meta/issues/110) | Future Phase |  |
