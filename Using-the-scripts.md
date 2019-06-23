# Import papers

Note: Importing papers of a post-meeting mailing needs extra care, because their milestone will be bumped to the next meeting even for plenary-approved papers.

Check that `parse-papers.pl` uses the next milestone.

Then, import an entire mailing by
```
./parse-papers.pl <  2019-06/2019-06-pre-Cologne.htm
```

You can stop and restart the processing as many times as you wish; the script is idempotent.