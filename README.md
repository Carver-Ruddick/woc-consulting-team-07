# WOC Support Desk

Group 7 · IS 3060 · Track B: AI & Analytics

An AI-assisted coded classroom prototype for Slide 10. It shows how WOC customers could submit and track a web support request and how a staff member could review a reply. The proposed production system would use Zendesk.

## WOC problem

WOC handles support across four separate channels. Email and Instagram tickets take about 24 hours to resolve, and late-fee waiver rates vary by channel. We recommend one help desk, staff-reviewed replies for common questions, and one late-fee policy.

## Project deliverables

- [Lab 2 — Tableau dashboard and memo](./lab–02/) — Shows where support requests pile up and which topics WOC could address through self-service.
- [Lab 3 — Thunkable FAQ prototype](./lab–03/) — Shows how customers could find answers about rentals, classes, and fees.
- [Lab 7 — Request tracker](./lab–07/) — Shows how WOC could centralize requests, assign ownership, and track progress.
- [Lab 8 — AI drafting test](./lab–08/) — Shows how staff review and revised instructions can improve AI-generated drafts.
- [Lab 10 — Image classifier and pilot plan](./lab–10/) — Shows how WOC could set accuracy and speed targets before rolling out AI.
- [Final presentation](./presentation/group-07-woc-presentation.pptx)
- [Support desk prototype source](./index.html) and [prompt log](./PROMPT-LOG.md)
## Run it

Open `index.html` in a modern browser. No installation, API key, internet connection or build step is required.

## 45-second demo

1. In **New request**, click **Use sample rental question**, then **Submit request**.
2. Click the ticket number and point out **Awaiting staff review**.
3. Open **Staff queue**, review the sample draft and click **Approve and publish to ticket**.
4. Return to **Track a ticket**. Show the **Responded** status and published reply.
5. If time allows, submit a **Late-fee dispute**. Show that the staff reply starts blank and requires a manual decision.

## Demo boundaries

Ticket data stays in this browser. Use fictional details only. The staff view is open for classroom demonstration. The prototype uses a sample rental reply template and simulates publishing to a ticket. A live model, staff authentication, customer notifications, live inventory, and a Zendesk integration would be future work.

## Repository

Add this folder to the team's project repo and link to it from the main README and Slide 10. Keep the included prompt log with the source. If the team requests changes, record the actual prompts and revisions as they happen.
