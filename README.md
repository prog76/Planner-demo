# Planner demo

[Open the public Planner demo](https://prog76.github.io/Planner-demo/)

This repository contains generated WebAssembly assets and the GitHub Pages
deployment workflow. The private [Planner repository](https://github.com/prog76/Planner)
builds and updates the payload automatically on pushes to its default branch.
The Pages workflow verifies the payload checksum and deploys it on push.

The private repository's Actions workflow authenticates with a write-enabled
deploy key scoped to this repository. No personal access token is required.
