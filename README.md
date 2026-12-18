# Close Call

Find the spot before it finds someone.

Close Call is an app for Jira and Jira Service Management, built on Forge. It is for safety managers on yards, plants and warehouses, and for the workers who report close calls (near misses).

- **Report.** Workers pin a close call on the site plan: on the portal form from a phone, by scanning a poster on the wall, or with **Report a close call** in Jira. Every report is a Jira work item, triaged as usual.
- **Serious ones.** The form asks whether someone could have been badly hurt. Those reports are marked on the map, and Jira's search finds them with `closeCallSerious = "yes"`. If someone should be told at once, put that search in a queue or a rule of your own. The scan counts every report alike.
- **Find.** The map marks the spot where close calls suddenly bunch up, not just the busiest one. A gate with many reports at a steady pace gets no ring.
- **Look.** Changes logged nearby just before are listed as leads, never as causes.
- **Act.** Raise the spot as a work item, and Close Call's Rovo agent drafts tomorrow's toolbox talk. Give the agent a planned job, and it says what happened after the last one like it.
- **Check.** 30, 60 and 90 days after a fix, Close Call looks at the spot again.
- **Automate.** A Jira Automation flow can call Close Call's agent too, with the step **Use agent**. Three flows ran on a test site: a toolbox talk for each new hotspot, a look before each planned change and a monthly summary by e-mail.

![Close Call's map of the sample yard: a ring around the close calls at Crane Road corner, a line to the container restack 7 m away, and the spot's story on the right](images/01-ring-and-lead.png)

*Eleven close calls in twelve days within 6 m, and the change that came the day before.*

## Preview in the browser

No Jira site at hand? The [browser preview](https://yibinli6.github.io/close-call/) needs no install. It runs Close Call's front end in your browser with made-up sample data. It is only a preview: the real app runs in Jira.

## Install

You need a Jira Cloud site on which you are a site admin. Reporting from the portal needs Jira Service Management, and the agent needs Rovo.

1. Sign in to your site as a site admin and open the [installation link](https://developer.atlassian.com/console/install/9159b385-32a2-457d-ab56-7f3b22686f50?signature=AYABePRZH23jwhgBtADDTSJxOzEAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBAsh6nmMK6zF4jhPtueAvOgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDMTPGyhsJb18wnvFDQIBEIA7U%2Fd%2B2Oq1mW5StVkfVHXzz22grni%2B6ACa8k71HeqqHUZ9Mw8CfgePmbUHbOgnV06QqqOK06%2B5nUfvOekAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgG9n7rBhRv23LTqUE5F3gmlAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMh5JDVDI3N5XmIdP%2FAgEQgDuTqiOv8YudOSTmZoAGfLrP2HXC5gzMPP1wtIF6r2v77rtz1o68tDMGIlfwJEDjiFtAmtR9vgyA0bTbsgAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEART3VkKtLtMiF8ipJpApvtcAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAw7GtMHpHQpx%2By76z4CARCAO%2BAkKZ6hWUJ6Ojf30PXOare80l%2Bs0JPMe7aVl4psnKgiRYlGMQf9%2BnlPEmsbvk9ZfDdsA4bVP7GV4zizAgAAAAAMAAAQAAAAAAAAAAAAAAAAAIxjeYeoXL1nj%2F%2BQhusXxi%2F%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADK1Yii62VE58JxXy%2B4RYcqerExwoMzyO9%2FOyp3jzd5R2Vd4ykwcstvNetaYzVQlreJPyGj2ZvsdPlKeYyY7tcBPC%2Bw%3D&product=jira), then click **Get app**.
2. Choose your site and click **Install**. About 40 seconds later it says "Installation successful".
3. In Jira, open **Apps** and choose **Close Call**. It is also in the sidebar of every space.

Close Call runs on Atlassian's Forge platform and sends nothing outside Atlassian. Outside AI tools can use it only if an admin turns on Atlassian's MCP server for it, which is off by default. To look around before you set up your own site, load the sample yard, which is made up, from Close Call's first page, as the testing instructions describe. The judges' guide also says [why Close Call is installed with an installation link](JUDGES.md#why-an-installation-link).

## Documents

- [JUDGES.md](JUDGES.md): testing instructions. Install Close Call, load the sample yard and try each part, step by step.
- [AGENT-TEST.md](AGENT-TEST.md): a blind test of the agent. 40 made-up reports, where each one happened, where the agent put it, and eight reports that try to trick it.
- [EVIDENCE.md](EVIDENCE.md): how well the scan works, from simulations against fair baselines and from planned tests on real data from New York City, including where it is weak.
- [PRIVACY.md](PRIVACY.md): the privacy policy. What Close Call reads, what it writes to your Jira and what it keeps.

## Support

Ask questions and report problems in [GitHub Issues](https://github.com/YibinLi6/close-call/issues). Issues are public, so do not post personal data, report texts or details of your site.

## AI tools

Close Call is original work, made for Codegeist 2026 and not based on an earlier project. It was developed with AI tools: Claude Code (Anthropic's Claude models) for research, design, code, tests, pictures and texts, and Google's Antigravity (Gemini and Claude models) for research, independent reviews, test reports, translations and first drafts of code, texts and one picture. The developer set the goal, decided what is published and approved the release.

The app itself calls no AI service and does not use Forge LLMs. Finding the spots, the leads and the checks after a fix are statistics. Its agent runs on Rovo, Atlassian's AI, and takes its numbers from Close Call's own actions.
