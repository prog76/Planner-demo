# Planner demo

Public static build of the Planner browser editor.

**Demo:** https://prog76.github.io/Planner-demo/

The application runs in the browser. The source and development history are in the private [Planner repository](https://github.com/prog76/Planner). This repository contains only the generated static demo and its deployment workflow.

The payload consists of numbered base64 chunks of a gzip-compressed tar archive. To publish a new build, prepare the static site for the `/Planner-demo/` base path, package it, replace all chunks, and update the SHA-256 in the workflow. A push to main deploys it to Pages.
