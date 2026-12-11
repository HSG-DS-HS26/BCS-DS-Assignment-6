# Distributed Knowledge Graphs

[TASKS.md](TASKS.md) contains the assignment tasks. This README covers the setup.

## Learning Objectives

1. Model information and relationships using knowledge graphs.

2. Specify and enforce access control policies for resources in decentralized data architectures.

3. Query distributed knowledge graphs using SPARQL and analyze the role of link traversal in data discovery and integration.

4. Develop an application that queries decentralized knowledge sources and integrate their data, while decoupling application logic from data storage.

5. Critically assess the technical and societal implications of decentralized data architectures, including their benefits, limitations, and trade-offs.

## Setup

If you run the project with Codespaces, the dev container includes the `comunica-sparql` and `comunica-sparql-link-traversal` commands used in Task 2. To run the server for Task 3, run `npm start` in the `Task3`folder. Then, go to **Ports** on Codespaces, choose or type port 5000 and open the server from the generated URL.

Without Codespaces, install the Comunica commands and run the Server for Task 3 using the instructions provided in [`TASKS.md`](TASKS.md).


## Layout

| Path | Purpose |
|------|---------|
| `Task3/` | Node.js project implementing an HTTP server for Task 3 |
| `Task3/app.js` | HTTP server implementation (TODO: complete) |
| `Task3/index.html` | Web page served by the HTTP server |
| `Task3/package.json` | Node.js project metadata, dependencies, and execution scripts |
| `query_group.rq` | SPARQL query for Task 2 (TODO: complete) |
| `query_friends.rq` | SPARQL query for Task 2 (TODO: complete) |
| `Report.md` | assignment report (TODO: complete) |
| `TASKS.md` | assignment instructions |
| `README.md` | project overview and documentation |

## AI Usage Disclaimer

LLMs supported code scaffolding and document layout during preparation of this assignment template. The TAs and coordinating professor designed the learning objectives and all student-facing material. They reviewed and tested generated code before release.