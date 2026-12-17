# Close Call privacy policy

Close Call is a Forge app for Jira and Jira Service Management. Workers report close calls, or near misses, on a site plan. Close Call finds spots where reports suddenly bunch up, raises work items for them, and checks whether fixes hold. A Rovo agent answers questions about it.

This page describes what version 3.2 of the code does with data. "I" means the developer of Close Call, one person.

## In short

- Close Call sends nothing outside Atlassian, and I run no servers. An outside AI tool can read its answers only if an admin turns on Atlassian's MCP server for the app, which is off by default.
- Close Call calls no AI service of its own. Its agent runs on Atlassian's Rovo.
- Its own storage holds no people's account ids, e-mail addresses or report texts.
- Reporters are told apart only by a salted hash, which is never stored.

## Permissions Close Call asks for

- `read:jira-work` and `write:jira-work`: reading and changing work items, their place data, links, assignees and comments, and reading spaces, work types, fields, user suggestions and the person's own permissions.
- `read:servicedesk-request`, `read:requesttype:jira-service-management` and `write:requesttype:jira-service-management`: service spaces, customer requests and request types.
- `write:app-data:jira`: the answers of the near() search function.
- `storage:app`: Close Call's own storage.

## What Close Call reads

The map, the Place panel and the Rovo agent read as the person using them, so Jira's permissions decide what they see. Background jobs, the portal pages, the near() function, the Place panel's label and a few checks, such as whether a work item or a note still exists, read as the app.

- Work items of a site: those with its place data. Close Call reads their title, description (its first 600 characters of text), status, reporter, created date, space, due date, resolution, when the status last changed, place data and, for a work item read on its own, its work type. For the agent it also reads a work item's links and whether a person is assigned to it.
- With them it reads the work items created in the last 2 days in the site's report space, the same fields, to find new reports whose place cannot be searched yet. It leaves alone those that have no place data.
- The daily check also reads the work items created in the last 7 days in the site's report space and in its spaces for changes, in case Jira never told Close Call about one. It does not read their reporter.
- New and changed work items: Close Call reads each one Jira tells it about, to see whether it belongs to a site. If not, it leaves it alone.
- Comments on a hotspot's work item, a change, or a work item the agent is asked about, to find the notes Close Call saved. It uses only their ids, times and its own comment properties.
- From the reporter, Close Call uses only the account id, to make the salted hash below. It does not look up reporters.
- When a hotspot's work item goes to the agent (see below), Close Call looks up the agent's own account by the name "Close Call" in Jira's user suggestions. It asks Jira whether the work item is assigned to the app's own account, to tell that account from the agent's. It also reads Jira's field list and the work item's assignee and "Agent Sessions" field. It reads who created the work item, to check that the person who hands it over is the person who raised it. It keeps nothing about who created it.
- Reports you already have: when a Jira admin or an admin of the site's report space brings in existing reports, Close Call reads, as that person, the work items of the chosen work type or request type in the chosen space created in the last 90 days. It shows their number and up to three titles. For a request type it reads up to 2,000 work items of its work type to find the ones of that request type.
- Setup data: spaces, work types and the fields on their create screens, link types, your site's address, and the person's own Jira permissions, such as where they may create work items.
- From Jira Service Management: service spaces, their request types and portal groups, the request type of a customer request, and whether a customer may open it.

The portal pages show the site plan with its place names and poster codes, and the names of the sites a shared form serves. A signed-in worker who opens their request also sees where it was placed, when it happened, how many other reports share its hotspot, and what was done and when, with the title of the fix when it is a change on the plan. For a hotspot set aside they see when, and the reason if it was picked from the list. The portal never shows other people's names or reports, or the words staff typed when they set a hotspot aside.

## What Close Call writes to your Jira

- Place data on work items, in a Jira entity property, partly searchable in Jira: the site; what the work item is (a report, a change or a hotspot); the spot, its zone, how exact it is, the width of a small zone a person confirmed, and where it came from; when it happened; the kind of hazard; a suggested place waiting for a person to confirm, with the words that point there; and when a person confirmed a place the Rovo agent suggested or put a change on the plan through the agent (never who).
  - On a change: whether its day comes from its due date, its creation or a person, when a person last set it (never who), and whether a person put it back on the plan after Jira called it off.
  - On a hotspot's work item: which hotspot it is, and a random token from the raise that made it.
  - The portal form's Close Call panel saves the site, the spot, the kind of hazard, the time and the Yes described next with the request.
  - When someone answers Yes to "Could someone have been badly hurt?", on the map's form, on the portal's or in the Place panel, the place data says so (`serious: yes`). A No, or no answer, is not stored anywhere.
  - Reports you already have: as the app, Close Call adds place data to the newest 500 of the work items read above, skipping those that already have some. It is a place from the portal panel or a poster code, a suggested place from the report's words, or a mark that the report waits for a place. Close Call changes nothing else on those work items and never overwrites place data.
  - The sample yard's made-up reports also carry a made-up stand-in for their reporter.
- Work items:
  - a report a person adds on the map, as that person;
  - one work item per hotspot, as the person who raises it on the map or through the agent, or as the app when a site raises them by itself. It goes to the space chosen for them, else the report space, else the first change space. It describes the spot in numbers and plain sentences, names the changes that line up with it, lists the keys of its reports, and links to up to 30 of them and to the change that lines up best. In the report space it quotes up to three reports and gives titles, of work items in that space only; anywhere else it gives keys only;
  - the sample yard's made-up work items, as the admin who loads it. One is moved to a done status.
- Giving a work item to the agent: a person who raises a hotspot's work item on the map, in a space that is not a service space, can give it to the Close Call agent. The box for this is ticked by default. Close Call then assigns the new work item to the agent, as that person, so that Jira starts an agent session on it. It never replaces an assignee. Once a session has started, it changes the last line of the description to say so. If it finds no account of the agent, it leaves nobody assigned.
- Titles: when a report's pin moves, Close Call changes only a title it filled in itself, such as "Close call at" a place. Titles people typed are never changed.
- Notes on a hotspot's work item: that it was set aside or put back, or that the fix is no longer in place (as the person who did it); results of the 30, 60 and 90-day checks, that close calls came back after a fix, and that a change no longer lines up (as the app).
- Notes saved through the Rovo agent, as the person: a toolbox talk on a hotspot's work item, or a review of a change on its own work item. They mention the person and say Rovo drafted them. Their comment property holds the site, the hotspot or change, the date and that Rovo drafted it.
- These notes are internal notes in service spaces, which customers do not see, and elsewhere comments that everyone who can open the work item reads.
- With a change review, after the same one confirmation, the agent can also put a work item that is on no plan yet onto the plan as a change, dated by its due date, and link it to an earlier change with Jira's "Relates" link. Both are done as the person.
- A "Report a close call" request type in a service space, when an admin of that space asks for it.
- The answers of the near() function, so that searches by distance stay current.
- Taking a work item off the plan: its place data is replaced by a small mark that says it was taken off, and when, so that Close Call does not put it back. No site and no person is in it.
- Deletions: the sample yard's work items (see below).

## What Close Call keeps in its own storage, and for how long

Close Call keeps a little data in Forge storage, which Atlassian hosts, separately for each Jira site. It holds no account ids except the agent's, no e-mail addresses, no reporter names, no hashes of them and no report texts. The only words people type into it are the site settings and the reason someone gives when they set a hotspot aside.

For each site, until it is removed:

- Settings: the site's name, the plan's size, the time zone, zones with their names, other names, outlines and poster codes, the report space and request type, the spaces where changes are tracked, the alert level, the largest ring, whether hotspot work items are raised by themselves, and the space they go to.
- The plan image: uploaded, pasted or the example that comes with Close Call, shrunk in your browser and stored in parts. A replaced image, and uploads that were never saved, are deleted when the site is saved, and uploads older than an hour also when another one starts.
- Hotspots: where the ring is, its dates and numbers, the keys of its reports, of the change that lines up and of changes it said no longer line up, the day of the change that lines up and a fingerprint of its dates and status (to notice when it is moved or called off), its state, its work item with status and space, when that work item was deleted, the fix date, when close calls came back, the 30, 60 and 90-day checks with their results, and whether, and when, someone said the fix is still in place. For one set aside: the reason chosen, the words typed, when, and its state before. For one put back: when. Never who.
- The last scan: when it ran, why, how long it took, and counts.
- Working records: the work item made for each hotspot, with its space and token, and whether it was to go to the agent; when the site's work items last changed, and the ids of the latest; scan queue markers; and whether the portal shows the report form.
- Reports you already have: one record of the latest run. It holds the chosen space and type, the ids of the work items it covers (at most 500), how far it got, counts and times. It stays after the run ends, until a new run replaces it.
- Each note saved through the agent: a record of its work item, comment, kind and time, to tell Close Call's notes from copies. Deleted with the site, or once Close Call sees the comment is gone.
- Each work item given to the agent from Close Call: the time, once per work item, so that the same work item is never given twice.
- Searches that use near(): which work item and what distance, dropped by the first scan after 30 days.
- For the sample yard: which made-up work items were made, the space they are in, and how far loading or removal has got.

For the whole installation, while Close Call is installed:

- one random salt for the reporter hash;
- the id of Jira's "Agent Sessions" field;
- the account id of the Close Call agent, and a mark once an agent session proved it is the agent's. This is the agent's account, not a person's. It is dropped if it no longer starts a session.

Of settings, the list of sites and hotspots, Close Call also keeps the previous version until the next change. Older versions become empty markers that expire after 30 days.

In your browser, the map keeps two things in local storage: whether you have seen its introduction for a site, and the id of the site you had open last (`close-call:last-site`).

## The reporter's salted hash

To count different reporters at a spot, Close Call tells reporters apart without knowing who they are.

- It joins the reporter's account id to a salt and hashes the result with SHA-256, keeping the first 20 hexadecimal characters. For the sample yard's made-up reports it hashes the made-up stand-in.
- The salt, 32 random bytes made once per installation, is kept in Close Call's storage and never sent anywhere.
- The hash is never stored. It exists only while Close Call works and in its pages in your browser, which count with it and never show it. Rovo answers never contain it.
- Because Close Call keeps the salt, the hash is a pseudonym, not anonymous: with the salt and an account id, one could find that account's reports. Close Call never turns a hash back into a person and keeps none to compare. Hashes go only to people who can open those work items in Jira.

## Close Call sends nothing outside Atlassian

- Close Call's manifest asks for no outside network access and names no remote servers. Its code calls only Jira, Jira Service Management, Forge storage and Forge's queue.
- Apart from the logs below, Close Call gives me nothing from your site. It has no analytics or tracking.
- Close Call calls no AI service of its own and does not use Forge LLMs. Its agent runs on Atlassian's Rovo. What a person asks the agent, and what Close Call's actions return, is processed by Atlassian's Rovo.
- Atlassian's developer console does not show developers the stored data of production installations ([View app storage](https://developer.atlassian.com/platform/forge/view-app-storage)).
- The "How it works" page links to three published sources. Your browser opens one only if you click it.
- An outside AI tool can read Close Call's answers only if a site or organization admin turns on Atlassian's MCP server for the app. It is off by default ([Rovo MCP module](https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-mcp/)). It then offers the eight reading actions and `suggest-places`, with the person's permissions.

## The Rovo agent

- Rovo is Atlassian's AI. Close Call adds an agent with its instructions, three skills and twelve actions; Rovo runs the conversation under Atlassian's terms.
- Eight actions only read:
  - `list-hotspots`: an overview of the sites the person can see.
  - `explain-hotspot`: one hotspot, with its numbers, the changes that line up, short quotes and its checks.
  - `find-close-calls`: reports by place, distance, dates, kind, words and whether someone could have been badly hurt, with counts and the newest 30.
  - `find-changes`: changes by place, dates and words, with close calls before and after.
  - `list-stray-reports`: reports with no place, with their words, and the site's place names.
  - `get-toolbox-brief`: facts for a toolbox talk about one spot.
  - `get-month-summary`: facts for a monthly safety summary. It gives counts, places, kinds of hazard, dates, work item keys and the titles of changes, but no names of people and no report texts.
  - `look-at-work-item`: one work item, its links and notes, and what it is to Close Call.
- Four write to Jira as the person:
  - `suggest-places`: place suggestions for reports with no place. A person confirms each on the map.
  - `save-toolbox-talk`: a toolbox talk on a hotspot's work item.
  - `save-change-review`: a review on a change's work item, and, if the person agreed, the change's place on the plan and a link to an earlier change.
  - `raise-work-item`: a hotspot's work item.
- The agent is told to write only after the person agrees; Rovo then asks them to confirm.
- Answers hold site, place and space names, counts, dates and times, kinds of hazard, statuses, the changes that line up with a spot, work item keys, links and titles, and short quotes from reports and changes (at most 300 characters each). Before an answer leaves Close Call, account ids, e-mail addresses and long hexadecimal strings such as hashes are removed, and the answer is kept under 60 KB.
- The month's summary, asked for in chat or by a Jira flow, is worked out at that moment, from what the person who asks can see in Jira. It also counts the reports where someone could have been badly hurt. Close Call keeps no copy. A flow can send Rovo's answer by e-mail. Jira then sends it, to the people the flow names.
- The agent's instructions tell it never to name, guess or describe who reported something, and never to quote a report in a toolbox talk. Close Call refuses to save a talk that repeats eight words in a row from a report. Where people who cannot open the reports may read a talk or review, the limit is six. Where enough text is left, it then offers a version without those words, for the person to confirm. A review saved as an internal note in the reports' own service space may quote reports.
- Close Call keeps nothing of the chat beyond the records above.

## When you remove a site or uninstall Close Call

Removing a site, which a Jira admin or an admin of its report space can do in its settings, deletes its records from Close Call's storage at once, including the record of "Reports you already have". A run that is still going stops. Empty markers for old versions expire after 30 days. Nothing is deleted from Jira: work items, notes, links, the request type and place data stay, also the place data that "Reports you already have" added.

Removing the sample yard also deletes in Jira, as the admin who removes it, the sample's made-up work items and the work items raised from its rings. Reports people sent stay.

Uninstalling Close Call:

- Close Call does nothing when it is uninstalled. Work items, notes, links, the request type and place data stay in Jira until you delete them.
- Close Call's storage follows Atlassian's rule: when an app is uninstalled, its data is "first 'soft deleted' and then retained for the rest of the retention period", which Atlassian gives as 28 days ([Data lifecycle for Forge-hosted storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)).

## Logs

- Close Call's backend writes short lines to Forge's logs, each with an event name and a few fields: ids of sites and hotspots, work item keys or ids, space keys, names of actions and of the inputs a save came with (never their values), counts, durations, yes/no values, HTTP status codes, the Jira API path without ids, error types and short codes.
- One exception: when adding the "Report a close call" request type fails, Jira's error message is logged too, shortened to 200 characters, with anything like an e-mail address, an account id or a link cut out.
- Close Call never logs report texts, people's names, e-mail addresses or account ids.
- Atlassian keeps these logs. I can read the past 30 days in Atlassian's developer console ([View app logs](https://developer.atlassian.com/platform/forge/view-app-logs/)).

## Questions and support

- Ask questions and report problems in GitHub Issues: https://github.com/YibinLi6/close-call/issues
- Issues there are public. Do not post personal data, report texts or details of your site.
- The data in your Jira, such as reporters and report texts, is managed by your Jira site's admins.

Last updated: 17 December 2026
