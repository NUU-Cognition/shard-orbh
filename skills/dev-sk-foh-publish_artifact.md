---
description: "Publish an HTML file or a folder as a NUU Artifact from an Orbh session (flint orbh artifacts publish): a new artifact or a new version, then pin its URL, keep it in the session as an object, and give the address and the URL in the report; the Artifacts shard (artf) has the shares, the access, the responses, and the other verbs"
orb:
  - "@v1/nuucognition/session/94bd4431-145d-4bb1-8469-7883a6f6dc71#flint/nuu-operations"
orbh-fleet:
  - storage-1112
  - shard-update-1209
---

> [!important] THIS FILE IS AN INSTRUCTION. WHEN REFERENCED IT IS MEANT TO BE TAKEN AS AN ACTION.

Run `flint shard start orbh` if you haven't already.

# Skill: Publish Artifact

A **NUU Artifact** is one HTML page (or a folder with an HTML page and its files) that NUU Artifacts keeps for an org or for the personal workspace of a person, with all its versions. A person opens it at `https://artifacts.nuucognition.com/<org>/<id>`. It is an object of the Objects Protocol: its address is `@v1/<org>/artifact/<id>#artifacts` (one version: `@v1/<org>/artifact/<id>@<n>#artifacts`), and its URI is `nuu://artifacts/artifact/<id>`.

A NUU Artifact is not a Mesh artifact. `flint orbh artifact <id> "<path>"` and the session key `artifacts` record the Mesh files of a session. `flint orbh artifacts …` (with an `s`) is the CLI of NUU Artifacts.

Use this skill when the work makes an HTML page that a person must open: a report, a board, a review page, a demo, or a chart. Publish the page, and give the person its URL. Do not send an HTML file by path when a person on another computer must open it.

**The Artifacts shard (`artf`) is the reference.** Load it (`flint shard start artf`) for each other task: a share with an org or a person (`shares`, `share`, `unshare`), the access rules, a page that takes a response of its viewer (`--respond`, the page code, the page state), the read of the responses, the other verbs, and the errors. The steps of a create are in [[sk-artf-create_artifact]], and the steps of a change, a share, or a response are in [[sk-artf-use_artifact]].

# Input

- The HTML file (at most 10 000 000 bytes), or a folder with an HTML page (`index.html`, or `--entry <path>`) and its files (at most 200 files)
- (Optional) A title and a description. The default title is the text of `<title>` of the page, else the name of the file or of the folder.
- (Optional) The org. The default is the org of the Flint (`flint.json#org.slug`), else the personal workspace.
- (Optional) A NUU Artifact that exists, when this page is a new version of it

# Rules

1. **The page runs in a sandbox.** The frame has no same origin: the page cannot read the cookies of `nuucognition.com`. Do not put a secret or a token in the page: each person who can read the artifact can read the source.
2. **A new version, not a new artifact.** When the page is a new version of a page that you published before, publish with `--update <address>`. The owner of the artifact, an admin of its org, or an editor of a share can publish a new version.
3. **Keep the source.** The NUU Artifact is the published copy. Keep the HTML file in the Flint when it is finished work (for example under `Media/Reports/`), or in the scratch folder of the session when it is a draft.

# Actions

1. **Check the page.** It has a `<title>`. A single file holds its CSS and its scripts. A folder links its files with relative links.
2. **Find an earlier version.** When the work published this page before, find its address: the report or the task of the work, the `OBJECTS` block of your Page, or `flint orbh artifacts list --mine --query "<words of the title>" --json`.
3. **Publish.**

   ```bash
   flint orbh artifacts publish "<file.html|folder>" --title "<title>" [--org <slug> | --personal] --json   # a new NUU Artifact
   flint orbh artifacts publish "<file.html|folder>" --update "<address>" --json                          # a new version
   ```

   With `--json`, stdout holds `{ artifact, version, created, added }`. Read `artifact.address`, `artifact.url`, and `version`. With `ORBH_SESSION_ID` set, the CLI also adds the NUU Artifact to the session as an object (`--no-add` stops that add).
4. **Check the object.** `added` is `{ sessionId, itemId, already }`; `already: true` is correct after a new version. When `added` is `null` with no `--no-add`, the add failed and the publish is done: stderr has `Warning: the object was not added to session <id>: <reason>`. Add the object yourself: `flint orbh objects add "<artifact.address>"`.
5. **Pin the URL**, so that the person opens it from the Orbh menu: `flint helper pins add "<url>" --name "<title>"`. After a new version the URL does not change: keep the pin.
6. **Record it.** Write the address and the URL in the Mesh file of the work (the report, the task note, or the notepad), and in the result of the turn. For an Ops task, a short comment can give the URL: `ops comment add <task> "<title>: <url>"`.

# Output

- The address and the URL of the NUU Artifact, and its version
- The NUU Artifact as an object of the session, and its URL as a pin
- The address and the URL in the Mesh file of the work and in the result
