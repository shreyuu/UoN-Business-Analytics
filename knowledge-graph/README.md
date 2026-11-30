# Knowledge graph

A knowledge graph of this repository's coursework, built with [graphify](https://pypi.org/project/graphifyy/): 1,142 concepts and 1,828 links across the modules, grouped into 81 communities.

- `graph.html` is the interactive graph. Download it and open it in a browser.
- `GRAPH_REPORT.md` summarises it: the most connected concepts, surprising links between modules, and questions the graph can answer.
- `graph.json` is the graph itself, in NetworkX node-link format.

This is a cleaned copy. The full graph stays out of git because its working folder holds private text. In this copy:

- the student ID is replaced by `[student-id]` (`studentid` inside node IDs);
- individual Bluesky users' handles from the CW2 analysis are replaced by "Bluesky user 1" to "Bluesky user 9";
- loyalty-card numbers from the Data at Scale shopping receipts are replaced by customer letters;
- the concepts taken from the group project recording's transcript are left out.

Some links were added after graphify's own extraction: concepts with the same name in different files, the dissertation's figures linked to its text, and a deeper read of the final dissertation PDF. Each link records whether it was stated in the source (EXTRACTED) or inferred (INFERRED, with a confidence score).
