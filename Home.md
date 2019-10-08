The issues for github repository https://github.com/jensmaurer/papers help processing papers submitted to ISO/IEC JTC1 SC22 WG21.

# General organization
- Labels indicate subgroup assignments.  Upon initial import, a paper has the labels specified by the paper author.  De-assign and re-assign labels as the paper progresses.  In general, simultaneous assignment to both CWG and EWG or both LWG and LEWG does not make sense.
- Milestones indicate WG21 meetings during which a paper will be processed.
- Use github "Projects" to arrange, group, and schedule reviews of papers. Create as many projects as you want. A github issue can be assigned to multiple projects at once.

# Processing guidelines
- If a paper will not be dealt with, assign it to the corresponding incubator group or assign a milestone further in the future.
- If a paper is waiting for updates from the author in a future mailing, de-assign the milestone. (The import of the future mailing will automatically assign the milestone for the next meeting.)
- If a paper is approved for a plenary straw poll (by CWG or LWG), assign the label "straw_poll". For papers that need approval by both CWG and LWG, do so only after both groups have approved the paper, and the moving subgroup has been identified. De-assign the label of the "other" subgroup. Consider using a suitable project or project column to indicate (local) approval.

# Tips for searching relevant papers
- Papers assigned to EWG, on the agenda for the next meeting: "label:lwg milestone:2019-02"
- Papers assigned to LEWG, waiting for an update from the author: "label:lewg no:milestone"
- Papers assigned to CWG, not yet processed by chair/scheduling helper: "label:cwg no:project"
- Papers targeted for plenary straw poll, to be moved by LWG: "label:lwg label:straw_poll"
- Papers not assigned to any subgroup: "no:label" (use label "info" for informational papers not requiring subgroup or WG21 action)