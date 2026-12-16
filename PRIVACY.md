# Close Call privacy policy

Close Call is an app for Jira and Jira Service Management, built on Forge, Atlassian's app platform. Workers report close calls (near misses) through a portal form and mark the spot on a site plan. Close Call looks for spots where reports suddenly bunch up, raises work items for them, and later checks whether the fix held. A Rovo agent answers questions about it.

This page describes what the app's code does with data. "We" means the developer of Close Call.

## In short

- Close Call works only inside Atlassian: in your Jira, and in the storage Atlassian hosts for Forge apps. It makes no calls outside Atlassian, and we run no servers.
- Close Call's own storage holds no account ids, e-mail addresses or report texts.
- Reporters are told apart only by a salted hash, which is worked out when needed and never stored.

## Permissions Close Call asks for

- `read:jira-work` and `write:jira-work`: reading and changing work items, their place data, links and comments, and reading spaces, work types and the person's own permissions.
- `read:servicedesk-request`, `read:requesttype:jira-service-management` and `write:requesttype:jira-service-management`: service spaces, customer requests and request types.
- `write:app-data:jira`: the answers of the near() search function.
- `storage:app`: Close Call's own storage.

## What Close Call reads

Close Call reads Jira and Jira Service Management through Atlassian's APIs. The map, the Place panel on a work item and the Rovo agent read work items as the person using them, so Jira's permissions decide what they see. Background jobs, the portal pages, the near() search function and the Place panel's label read as the app.

- Work items of a site: those that carry Close Call's place data for it, and those created in its report space in the last two days. Close Call reads their title, description (it uses the first 600 characters of text), status, reporter, created date, space, work type, and Close Call's place data on them.
- New and changed work items: Jira tells Close Call whenever someone creates or updates a work item. Close Call reads that work item, including its resolution and when its status last changed, to see whether it belongs to a site. If it does not, Close Call leaves it alone.
- From the reporter, Close Call uses only the account id, to make the salted hash below. It does not look up people.
- Setup data: spaces, work types and the fields on their create screens, link types, your site's address (for links to work items), and the person's own Jira permissions.
- From Jira Service Management: service spaces, their request types and portal groups, the request type of a customer request, and whether a customer may open it.

The portal pages show the site plan with its place names and poster codes. A signed-in worker who opens their request also sees where it was placed, how many other reports share its hotspot, and what was done about it and when. The portal never shows other people's names or reports, or the words staff typed when they set a hotspot aside.

## What Close Call writes to your Jira

- Place data on work items, in a Jira entity property: the site, what the work item is (a report, a change or a hotspot), the spot on the plan and its zone, how exact the place is and where it came from, when it happened, the kind of hazard, a suggested place waiting for a person to confirm (with the words that point there), the time a person confirmed a place the Rovo agent suggested (never who), and on a hotspot's work item, which hotspot it is. Jira indexes some of these values so that they can be searched.
  - When a worker sends the portal form, Close Call's panel on the form saves the spot, the kind of hazard and the time with the request.
  - The sample yard's made-up reports also carry a made-up stand-in for their reporter.
- Work items:
  - a report a person adds on the map, as that person;
  - one work item per hotspot, as the person who raises it, or as the app when a site raises them by itself. It describes the spot in numbers and plain sentences, names the changes that line up with it, quotes up to three reports from the same space, and lists the keys of its reports;
  - the made-up work items of the sample yard, as the admin who loads it. One of them is moved to a done status, as part of the sample.
- Titles: when a report's pin moves, Close Call changes its title only when Close Call filled in that title itself, such as "Close call at" a place. Titles people typed are never changed.
- Links from a hotspot's work item to its reports and to the change that lines up with it.
- Internal notes on a hotspot's work item: that it was set aside or put back, or that the fix is no longer in place (as the person who did it); results of the 30, 60 and 90-day checks, and that close calls came back after a fix (as the app). In service spaces, customers do not see internal notes.
- A toolbox talk saved through the Rovo agent: an internal note by the person who saved it, which names them and says it was drafted with Rovo. The note carries a comment property with the site, the hotspot and the date.
- A "Report a close call" request type in a service space, when an admin of that space asks for it.
- The answers of the near() function, which Close Call adds to Jira's search, so that searches by distance stay current.
- Deletions: the sample yard's work items, when an admin removes the sample yard (see below), and a work item's place data, when a person takes it off the plan.

## What Close Call keeps in its own storage, and for how long

Close Call keeps a small amount of data in Forge storage, which Atlassian hosts for the app, separately for each Jira site it is installed on. It holds no account ids, e-mail addresses, reporter hashes or report texts. The only words people type into it are the site settings and the reason someone gives when they set a hotspot aside.

For each site set up in Close Call, until the site is removed:

- Settings: the site's name, the plan's size, the time zone, zones with their names, other names, outlines and poster codes, the report space and request type, the spaces where changes are tracked, the alert level, the largest ring, and whether hotspot work items are raised by themselves.
- The plan image, if one was uploaded. A replaced image is deleted when the new one is saved.
- Hotspots: where the ring is, its dates and numbers, the keys of its reports and of the change that lines up with it, its state and its work item, the fix date, the 30, 60 and 90-day checks with their results, and whether someone said the fix is still in place, and when. For a hotspot set aside: the reason chosen, the words typed, when, and its state before. For one put back: when. Never who.
- The last scan: when it ran, how long it took, and counts.
- Small working records: the work item made for each hotspot, when the site's work items last changed (with the ids of the work items that changed most recently), scan queue markers, and whether the portal shows the report form.
- Searches that use near(): which work item and what distance, dropped after 30 days.
- For the sample yard: which made-up work items were made, and how far loading or removal has got.

For the whole installation, as long as Close Call is installed: one random salt, used for the reporter hash.

For settings and hotspots, Close Call keeps the version before the latest until the next change. Older versions are replaced by empty markers that expire after 30 days.

In your browser, the map remembers only whether you have seen its introduction for a site.

## The reporter's salted hash

Close Call counts how many different people reported the close calls at a spot, and checks that a hotspot does not rest on one person's reports. For that it has to tell reporters apart without knowing who they are.

- Each time it reads work items, Close Call joins the reporter's account id to a salt and hashes the result with SHA-256, keeping the first 20 hexadecimal characters. For the sample yard's made-up reports it hashes the made-up stand-in instead.
- The salt is 32 random bytes, made once for each installation and kept in Close Call's storage. It is never sent anywhere.
- The hash is never stored. It exists only while Close Call works, and in Close Call's pages in your browser, which use it for counting and never show it. Rovo answers never contain it.
- Because Close Call keeps the salt, the hash is a pseudonym, not anonymous: with the salt and an account id, one could tell which reports came from that account. Close Call never turns a hash back into a person and keeps no hashes to compare. The hashes go only to people who can open those work items in Jira.

## Nothing leaves Atlassian

- Close Call's manifest asks for no outside network access and names no remote servers, so the app cannot send data outside Atlassian. Its code calls only Jira, Jira Service Management, Forge storage and Forge's queue.
- We run no servers. Apart from the logs described below, Close Call gives us nothing from your site. It has no analytics or tracking.
- Close Call has no AI service of its own and does not use Forge LLMs. Its agent runs in Rovo, which is Atlassian's.
- Atlassian's developer console does not show developers the stored data of production installations ([View app storage](https://developer.atlassian.com/platform/forge/view-app-storage)).
- The "How it works" page links to three published sources. Your browser opens one only if you click it.
- Close Call also offers its Rovo actions as tools through Atlassian's MCP server. An outside AI tool can use them only if a site or organization admin turns this on in Atlassian Administration; it is off by default ([Rovo MCP module](https://developer.atlassian.com/platform/forge/manifest-reference/modules/rovo-mcp/)). The tool then gets the same answers as the Rovo agent, with the permissions of the person using it.

## The Rovo agent

- Rovo is Atlassian's AI. Close Call adds an agent with its instructions, three skills and eight actions; Rovo runs the conversation under Atlassian's terms.
- The actions read work items as the person in the chat, so report texts and titles come only from work items they can open in Jira.
- Answers hold site and place names, counts, dates and times, kinds of hazard, statuses, the changes that line up with a spot, work item keys, links and titles, and short quotes from reports (at most 300 characters each). Before an answer leaves Close Call, account ids, e-mail addresses and long hexadecimal strings such as hashes are removed, and the answer is kept under 60 KB.
- The agent's instructions tell it never to name, guess or describe who reported something.
- Two actions write to Jira, as the person in the chat: one saves place suggestions on reports that have no place (a person then confirms each on the map), the other saves a toolbox talk as an internal note on a hotspot's work item. The agent is told to save only after the person agrees.
- Close Call keeps nothing from the chat.

## When you remove a site or uninstall Close Call

Removing a site, which a Jira admin or an admin of the site's space can do in its settings:

- Close Call deletes the site's records from its storage at once. Empty markers for old versions expire after 30 days.
- Nothing is deleted from Jira. Work items, notes, links, the request type and the place data on work items stay.

Removing the sample yard:

- In Jira, Close Call deletes the sample's made-up work items and the work items raised from its rings, as the admin who removes it. Reports people sent stay.
- Then it deletes the sample's records from its storage, as above.

The salt stays as long as Close Call is installed.

Uninstalling Close Call:

- Close Call does nothing when it is uninstalled, so it removes nothing from Jira. Work items, notes, links and the request type stay until you delete them in Jira, and Close Call does not remove the place data on work items.
- Close Call's storage follows Atlassian's rule for Forge-hosted storage: when an app is uninstalled, its data is "first 'soft deleted' and then retained for the rest of the retention period", which Atlassian gives as 28 days from uninstalling. See [Data lifecycle for Forge-hosted storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

## Logs

- Close Call's backend writes short log lines to Forge's logs. Each line has an event name and a few fields: ids of sites and hotspots, work item keys or ids, space keys, the name of the action or request, counts, durations, yes/no values, HTTP status codes, the Jira API path with ids taken out, error types and short codes.
- One exception: when adding the "Report a close call" request type fails, Jira's error message is logged too, after anything that looks like an e-mail address, an account id or a link is cut out, and shortened to 200 characters.
- Close Call never logs report texts, people's names, e-mail addresses or account ids.
- Atlassian keeps these logs. The developer can read them in Atlassian's developer console, which shows the past 30 days ([View app logs](https://developer.atlassian.com/platform/forge/view-app-logs/)).

## Questions and support

- Ask questions and report problems in GitHub Issues: https://github.com/YibinLi6/close-call/issues
- Issues there are public. Do not post personal data, report texts or details of your site.
- The data in your Jira, such as reporters and report texts, is managed by your Jira site's admins.

Last updated: 15 December 2026
