# Environment check

Use actual evidence: successful reads of required files; available host capabilities; authorized access; completed operations and readback. Do not probe by executing arbitrary scripts, making unauthorized changes or exposing credentials.

| Check | Evidence |
|---|---|
| Package | Required files readable; if a digest or archive validator is available, report its actual result |
| Repository | Authorized read at a fixed commit |
| Native Skill | Host explicitly supports installation and has an authorized installation route |
| Project | Host can create or modify the intended persistent workspace |
| Local | Host has access to a user-approved local destination |
| Export/research | Relevant tools are actually available |

Classify each as CONFIRMED, UNAVAILABLE or UNKNOWN. Unknown is not success. No independent cross-host tests have been completed.
