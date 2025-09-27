
# Splunk Cheat‑Sheet — Quick Reference

Check Sheet for each important piece of your query — each item has: a one-line **definition**, a tiny **example**, and a one-line **explainer**. Use this as a compact reference while building or reviewing Splunk searches.

---

## Core search building blocks

| Term                                          | Definition                                                                             |                                                                                                  Example | Explainer                                                                                     |
| --------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------: | --------------------------------------------------------------------------------------------- |
| **index / source**                            | choose dataset and event source to search                                              |                        `index="win10_indexer" source="WinEventLog:Microsoft-Windows-Sysmon/Operational"` | returns events from the `win10_indexer` index and the Sysmon Windows EventLog source          |
| **Boolean group** `(AND / OR with ())`        | combine filters logically and group with `()` to control precedence                    | `(Image="*WMIC.exe" AND CommandLine="*shadowcopy*") OR (Image="*vssadmin.exe" AND CommandLine="*list*")` | matches events that satisfy either the WMIC shadowcopy pattern or the vssadmin list pattern   |
| **eval / coalesce**                           | create/transform fields; `coalesce(a,b)` returns first non-null value                  |                                         `eval parent_key = coalesce(ParentProcessGuid, ParentProcessId)` | sets `parent_key` to the GUID if present, otherwise the numeric PID                           |
| **transaction ... maxspan=3m**                | group related events into a single transaction using a key and time window             |                                                                      `transaction parent_key maxspan=3m` | groups events with the same `parent_key` that occur within 3 minutes into one transaction     |
| **pipeline search after transaction**         | filter transactions by requiring contained event characteristics                       |              `search Image="*WMIC.exe" CommandLine="*shadowcopy*" AND Image="*vssadmin.exe" EventCode=1` | only keeps transactions that include both the WMIC shadowcopy call and a vssadmin EventCode=1 |
| **eval replace(...)**                         | use `replace(field, "regex", "replacement")` to modify strings                         |                                         `eval parent_image_name = replace(ParentImage, "^.*\\\\\\", "")` | removes everything up to the last backslash to get just the executable name                   |
| **eval lower(...)**                           | normalize text to lowercase for case-insensitive matching                              |                                                `eval parent_image_name_lower = lower(parent_image_name)` | creates a lowercase version for safe comparisons                                              |
| **join with subsearch**                       | join main results with a subsearch by common field(s); `type=left` keeps all main rows |                                         `join parent_image_name_lower type=left [ search index=...]`<br> | Joing the main results with search in new                                                     |
| **table field1, field2, ...**                 | keep/format only the listed fields for output                                          |                            `table _time, ParentProcessGuid, Image, CommandLine, parent_image_name_lower` | presents those fields as the final columns in your results                                    |
| **eval flag = if(isnotnull(...),"yes","no")** | create a flag field using conditional logic; `isnotnull()` checks for existence        |                            `eval registry_key_added = if(isnotnull(target_filename_lower), "yes", "no")` | marks `yes` when a matching registry target filename was found, otherwise `no`                |
| **isnotnull(field)**                          | returns true when field exists and is not null/empty                                   |                                                                 `where isnotnull(target_filename_lower)` | filters to rows that have a populated `target_filename_lower`                                 |

---

## Short regex quick‑glossary

| Symbol |       Example | Explainer                                                                          |
| -----: | ------------: | ---------------------------------------------------------------------------------- |
|    `^` |        `^abc` | matches strings that start with `abc`                                              |
|    `$` |        `abc$` | matches strings that end with `abc`                                                |
|    `.` |         `a.c` | any single character (except newline by default); matches `abc`, `a1c`             |
|    `*` |         `ab*` | 0 or more of previous token; matches `a`, `ab`, `abb`, ...                         |
|    `+` |         `ab+` | 1 or more of previous token; matches `ab`, `abb`, but not `a`                      |
|    `?` |     `colou?r` | optional token; matches `color` or `colour`                                        |
|   `.*` |     `^.*\\\\` | greedy match of any characters; often used to strip prefixes to the last backslash |
|   `[]` | `[A-Za-z0-9]` | character class; matches a single alphanumeric char                                |

