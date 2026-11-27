# Mirage Recruiting Hub — Local Sample

This is the current fictional demo, packaged to run on your computer. It includes six fictional roles, 57 fictional candidates, the latest Mirage UI, candidate search, editable tasks and comments with @mentions, owners and due dates, My Work, metrics, checklist templates, intake imports, onsite agenda and printout previews, and settings/recovery.

## Install and open

1. Install **Node.js 22.13 or newer**, including npm, from https://nodejs.org/ if it is not installed. No Ashby key, Google account setup, Codex, or cloud account is required.
2. Extract the ZIP completely. Keep all the files together in the extracted folder.
3. On **Mac**, double-click **Start Local Sample.command**. On **Windows**, double-click **Start Local Sample.cmd**.
4. First launch installs dependencies from npm and needs internet access. This may take a few minutes. Later launches reuse the installation.
5. The sample opens at **http://127.0.0.1:5174/**. If a browser does not open, paste that address into your browser.
6. Keep the terminal window open while using the sample. Press **Control+C** there to stop it. Run the same launcher to open it again.

If the launcher does not open, use Terminal (Mac) or PowerShell/Command Prompt (Windows) in the extracted folder, then run:

```sh
npm start
```

To verify Node/npm, run `node --version` and `npm --version`. On Mac, a new terminal may be needed after installing Node.

## Try these features

- Search for **Candidate 011** from Open Roles and click the result.
- In a candidate profile, select **Recruiter A** under Editing As, then try owners, calendar due dates, status, completion, and Edit & Comments. Type `@` in a comment to mention a fictional teammate.
- Use **My Work** and **Metrics** to see those task changes reflected in the demo.
- Use **New Role** and **Operations → Checklist Templates** to edit checklists or build reusable templates. Intake imports accept pasted content and a simulated linked-document import.
- Open an onsite candidate, choose **Onsite & Printout**, and preview the saved fictional agenda. Agenda and logistics have separate Save buttons. **Create Demo Document** records a simulated document; it does not create a Google Doc.
- Use **Reset Demo** in the banner to restore the original fictional data and clear demo preferences/progress in that browser.

## How this differs from the real hub

All roles, candidates, counts, teammate identities, interviewer labels, comments, schedules, and task examples are fictional. Ashby, Google, Slack, travel, lunch, and scheduling shortcuts are simulated. No messages are sent, no real documents/events are created, and no recruiting records are accessed or modified.

Edits save only in this browser on this computer. Another person opening their copy gets separate data; changes are not shared. Different browsers and local ports also have separate saves. Clearing browser site data or selecting Reset Demo clears demo progress. You can use Settings & Recovery to export a demo backup before resetting.

This copy does not update automatically when the real hub changes. It is not connected to the real hub, even if both are running. The real hub uses port 5173; this sample uses port 5174. The local address works only on the computer running the launcher. Sharing this ZIP lets another person run their own independent sample.

Do not enter real candidate information, company secrets, passwords, or API keys. No credential entry is needed.

## Troubleshooting

- **Site cannot be reached:** start the launcher and keep its terminal open. Use the URL printed there.
- **Port 5174 already in use:** the sample may already be running. Open the printed link, or close the terminal running that sample. Do not stop the real hub on port 5173.
- **Use a different sample port:** in Mac Terminal run `SAMPLE_PORT=5176 npm start`. In Windows PowerShell run `$env:SAMPLE_PORT=5176; npm start`. Use the link printed by the launcher. That port has separate browser saves.
- **Dependency installation failed:** check internet access, confirm Node/npm are installed, then run the launcher again. The download excludes node_modules and installs dependencies on first launch.
- **Missing or damaged dependency files:** stop the sample, run `npm ci`, then `npm start` from the extracted folder.
- **Task controls are disabled:** choose a fictional teammate under Editing As.
- **An external shortcut shows a notice:** expected; outside-service actions are simulated in this sample.

The Mac launcher and extracted app are verified on macOS. A Windows launcher is included; it has not been tested on a Windows machine.

## Optional developer checks

After installation: `npm test` runs 28 workflow/privacy checks, and `npm run check` checks TypeScript. No build step is needed to run this local sample.
