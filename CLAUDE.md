# 404 Trans-System - working rules

- Siemens S7-300 CPU 315-2DP, STEP 7 v5.5/5.7, STL / AWL sources. Machine in production.
- Every modified block: new VERSION (digits 0-15), dated header note, version in the file name, single-block file in READY_TO_DOWNLOAD, README row / change log updated, file sent to the user.
- Commit and push to main.
- STL layout (user rule 2026-12-16): a blank line after every jump (JU / JC / JCN / JNB ...) and before every jump target label.
- Build new versions on the user's latest source when the user provides it (keep the user's symbol names).
- Big changes: prepare, then wait for the user's GO. Never "download all blocks": blocks are loaded one by one.
