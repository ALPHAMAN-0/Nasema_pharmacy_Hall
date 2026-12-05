# 11. Risks and technical debt

Highest priority first. Only items found in the repository are listed.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | The git history holds an auto-run editor task and a script that were removed. The task ran a script on folder open. Commit `cd64c5d` added them, and commit `c7997cf` (2026-11-01, message "remove injected malware") removed them. The current tree has neither. | Git history: commits `cd64c5d` and `c7997cf`. Current tree: no editor-task folder and no public fonts folder. | Anyone who clones the full history and opens it in an editor that runs folder tasks can run the script. | Scan the full history before the repository is cloned or forked more widely. Decide with the owner whether to rewrite history. Do not open older commits in an editor. |
| R-02 | No automated checks. There are no tests, no HTML validation and no link checks. | No test files. The only workflow is the deploy workflow. | Regressions in layout, links or accessibility are found by hand, if at all. | Add an HTML validator and a link check to the workflow. |
| R-03 | The README mentions "View on GitHub" buttons, but `index.html` has none. The README also says to remove them if the app repository is private. | `README.md` (Notes), `index.html` | The README describes a page that does not exist. | Update the README, or add the links if they are wanted. |
| R-04 | The README says the app is not open source, and it links to the app's code repository. Its visibility is not stated. | `README.md` (Notes) | Readers cannot tell whether the linked repository is public. | State the app repository's visibility in the README. |
| R-05 | The page depends on Google Maps. It needs internet, and the map is a third-party embed. | `index.html` (map iframe), `README.md` | The map is blank offline. The text location next to it still shows. | Keep the text address next to the map, or use a static image. |
| R-06 | The contact email and the LinkedIn link are in plain HTML, where scrapers can read them. | `index.html` (Contact section and footer) | Spam to the contact address. | Use a contact form, if this matters. |
| R-07 | Pages may publish from this repository as well as from the separate site repository. The README calls this folder a bundle for another repository. | `.github/workflows/deploy.yml`, `README.md` | Two copies of the site may be published. | Confirm the Pages setting for this repository. |
| R-08 | Feature claims on the page (for example FEFO selling and the prescription gate) cannot be checked in this repository. | `index.html` (features and tech sections) | The claims can drift from the app. | Link to the app's tests or docs when they are public. |
| R-09 | Older agent-generated notes sit in the repository root. They are not part of `docs/`. | Repository root: `ARCHITECTURE.md`, `CLAUDE.md`, `ShowcasePage.md`, `DeployWorkflow.md`, `Instruction.md` | They can drift from the page and the workflow. | Move or remove them after review. |

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `README.md`, git history
