![Maintenance Work Orders: Open work orders, overdue orders, preventive work on time and assets that are down, with downtime by asset.](.github/maintenance-work-orders.png)

# Maintenance Work Orders

An open source maintenance work order system for a plant maintenance team, with a status board, a weekly calendar, preventive schedules and a parts inventory. Use the maintenance work order system as it is, or ask an AI agent such as Claude Code for each change your plant needs.

**[Run the maintenance work order system on your machine](https://elements.dev/apps/maintenance-work-orders)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Board.** Drag a work order between Requested, Scheduled, In progress, On hold and Done. Everyone watching the board sees the card move.
- **Technician timer.** A technician starts, pauses and finishes a job from the work order page. The page keeps the time spent on the job.
- **Problem reports.** A requester reports a problem on an asset, and follows the status of each request on the My requests page.
- **Preventive schedules.** A schedule creates a work order for an asset every number of days or weeks. A job checks for schedules that are due every 15 minutes.
- **Parts and photos.** A technician records the parts used on a work order and attaches photos of the repair. The parts page lists each part that is at or below its reorder point.
- **Dashboard and history.** The dashboard shows open work, overdue orders and downtime by asset. Each asset page lists its work history with the parts used.

## Elements

You continue building the maintenance work order system with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This maintenance work order system is built with these parts of Elements:

- **Live tables.** Work orders, notes, parts used, photos and the parts list update on every open page when one person changes them.
- **Sign-in and sessions.** Manager, technician and requester accounts, each with its own navigation and the work orders it can see.
- **Jobs and cron.** A cron schedule runs every 15 minutes and starts a job that creates the work orders for preventive schedules that are due.
- **RPC functions.** The browser calls server functions directly, such as the functions that start, pause and finish a job or record a part used.
- **File uploads.** A technician uploads photos to a work order from the browser, and the server stores them.
- **Migrations.** SQL files define the tables and the sample plant, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
