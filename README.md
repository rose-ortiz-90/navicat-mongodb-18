<h1 align="center">Navicat Mongodb 18 - MongoDB Database GUI and Admin Tool on Windows 10/11</h1>

<p align="center"><i>Navicat Mongodb 18 is a desktop application for visually managing MongoDB databases on Windows. It gives database administrators and backend developers a graphical interface for querying, editing documents, tuning aggregation pipelines, and moving data between connections without writing every command by hand.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-2ea44f?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Navicat Mongodb 18 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://rose-ortiz-90.github.io/navicat-mongodb-18/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Navicat Mongodb 18

Navicat Mongodb 18 is a commercial MongoDB database management GUI from PremiumSoft, the company behind the long-running Navicat line of database tools. Unlike the bare mongo shell or a browser-based admin panel, it puts documents, collections, indexes, and aggregation stages into a persistent desktop workspace where you can see and edit them directly.

It was built for the day-to-day reality of working with MongoDB on a Windows machine: connecting to local and remote instances, inspecting nested BSON documents, building queries against unfamiliar collections, and copying data between environments. It runs as a standard desktop app and sits alongside your editor, terminal, and MongoDB server tools rather than replacing them.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Network | Connection to a MongoDB 3.6+ server | Low-latency link to production and staging clusters |
| Storage | 500 MB free disk space | 1 GB free on an SSD |
| MongoDB | MongoDB 3.6 and later | MongoDB 6.0 or 7.0 with replica sets |

## What It Does

* Connects to local, remote, and cloud-hosted MongoDB instances over standard connection strings and SSH tunnels.
* Displays collections and documents in a grid or tree view so nested arrays and subdocuments can be expanded in place.
* Builds queries visually, letting you drag fields and set operators instead of typing raw filter syntax.
* Edits aggregation pipelines stage by stage, previewing the output of each stage as you add it.
* Validates documents against JSON Schema rules and reports which records break the collection validator.
* Transfers collections and databases between two connections, with field mapping and conflict handling.
* Exports query results and whole collections to JSON, CSV, and other flat formats.

## Why It's Useful

MongoDB documents are rarely flat. A single record can hold nested objects, arrays of subdocuments, and mixed types, and reading that through a terminal means scrolling through dense JSON until your eyes glaze over. A visual tree makes the shape of a document obvious at a glance, which matters when you are debugging why a query returns nothing or why an update overwrote a field you did not expect.

Aggregation pipelines are where most people get stuck. The stages depend on each other, and a mistake in stage three only shows up in the final output. Being able to run the pipeline up to a given stage and look at the intermediate documents turns a long trial-and-error loop into a few quick clicks.

Moving data between a staging cluster and production, or pulling a subset of records down for local testing, is another task that is painful by hand. A transfer tool with field mapping and a preview step removes the risk of dumping the wrong collection into the wrong database, and it keeps the whole operation reviewable before anything is written.

## Getting Started

1. Run the Navicat Mongodb 18 installer, accept the default install location, and launch the program from the Start menu.
2. Click Connection > MongoDB, paste your connection string or fill in host, port, and authentication, then press Test Connection.
3. In the connection properties, open the SSH tab if your server sits behind a jump host and add the tunnel details there.
4. Double-click the saved connection in the left pane to open it, then expand a database and a collection to confirm documents load.
5. Right-click the collection and choose Open Query to run a first filter, then use the visual builder to add a condition and press Run.

## Common Tasks

**Find documents that fail validation.** Open the collection, switch to the Validation tab to see the active JSON Schema, then run a query that filters on the failing field. The result grid highlights the documents that break the rule.

**Build an aggregation pipeline.** Right-click a collection and choose Aggregation. Add stages one at a time in the pipeline editor, and check the preview pane after each stage to confirm the documents look right before saving.

**Copy a collection to another server.** Use Tools > Data Transfer, pick the source and target connections, select the collection, and map any fields that differ. Review the summary and start the transfer.

**Edit a document in place.** Double-click a document in the result grid, change the field values in the editor, and press Save. Navicat writes the update back to the collection and refreshes the row.

## FAQ

### Can Navicat Mongodb 18 connect to MongoDB Atlas?

Yes. Paste the Atlas connection string into the connection dialog and add your database user credentials. If your Atlas cluster restricts IP access, add your machine's address to the Atlas allowlist first.

### Does it support replica sets and sharded clusters?

It connects to replica sets and sharded clusters through the standard connection string format. You can browse databases and collections across the cluster from a single connection entry.

### Can I edit documents that contain nested arrays?

Yes. The document editor expands arrays and subdocuments as separate editable nodes, so you can change an element inside an array without rewriting the entire field.

### Does the aggregation editor show intermediate results?

Each stage in the pipeline editor has its own preview. You can inspect the documents produced after any stage before adding the next one, which makes it easier to catch a bad match or group early.

## Notes

Navicat is a registered trademark of PremiumSoft CyberTech Ltd. MongoDB is a trademark of MongoDB Inc. Navicat Mongodb 18 is a commercial product and is not affiliated with MongoDB Inc. or affiliated with any MongoDB distribution.