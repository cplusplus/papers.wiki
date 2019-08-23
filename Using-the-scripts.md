# Import papers

Note: Importing papers of a post-meeting mailing needs extra care, because their milestone will be bumped to the next meeting even for plenary-approved papers.

Check that `parse-papers.pl` uses the next milestone (see variable definition at the top of the script).

Then, import an entire mailing by
```
./parse-papers.pl <  2019-06/2019-06-pre-Cologne.htm
```

For a post-meeting mailing, first import the mailing without bumping milestones by
```
./parse-papers.pl -noms <  2019-08/2019-08-post-Cologne.htm
```

Then, close all plenary-approved papers with a corresponding comment (in line 40, change to the right date):
```
./parse-sd1.pl < 2019-08/sd-1.htm
```

Finally, import the post-meeting mailing again, bumping milestones (milestones of closed issues are never modified):
```
./parse-papers.pl < 2019-08/2019-08-post-Cologne.htm
```

You can stop and restart the processing as many times as you wish; the script is idempotent.

# Maintenance work by subgroup chairs

* Check new papers whether they are assigned to both EWG and CWG or to both LEWG and LWG. If so, decide which subgroup should handle the paper first (likely, the Evolution subgroup).

# Best practices for creating the meeting schedule

## Example: EWG

* Create a new github project, named according to the pattern "EWG in Tumbleweedtown 2038".
* Within the project, create columns for each weekday.
* Use github's project facilities to drag & drop papers to the appropriate weekday. Use the search pattern "label:ewg" to find papers on the table.
* Close papers that are superseded or abandoned.
* Use `scripts/create-ewg-html.pl` to output HTML for the schedule. Before doing so, fix the project path inside the script to refer to the current project. Unfortunately, the project-id is the github internal id, not the one that is shown in the github.com URL.  To find out the internal id, use "view source" on the github project view (the one showing all columns) and look for "projects:" followed by a number.
* Cut & paste the HTML that was produced onto the EWG meeting wiki page.