# Workflow Walkthrough

[Back to the project overview](../README.md)

The task, locations, and evidence below are fictional. The approval route follows the application's role-based workflow.

## Verify emergency exit signage

| Field | Example |
| --- | --- |
| Location | North Site |
| Sublocation | Receiving Area |
| Created by | Head Manager |
| Assigned to | Worker |
| Checklist | Inspect the exit sign, verify that it is illuminated, and check that the path is clear. |
| Evidence | Attach a photo showing the sign and the clear exit path. |

1. The worker starts the task, completes the checklist, and attaches the required photo. Submission sends the task to the RM Leader.
2. The RM Leader checks the evidence. After approval, the Location Leader reviews the submission, followed by the Operations Manager.
3. The Head Manager gives the final approval and the task moves to **Completed**.

```mermaid
flowchart LR
    Worker["Worker submits"] --> RM["RM Leader"]
    RM --> LL["Location Leader"]
    LL --> OM["Operations Manager"]
    OM --> HM["Head Manager"]
    HM --> Done["Completed"]
```

### When a reviewer requests a revision

Suppose the Location Leader returns the task because the photo shows the sign but leaves the exit path out of frame. The task moves to **Needs revision** and the worker receives the reviewer's reason. The worker adds a wider photo and resubmits. The assignment returns to the RM Leader and follows the approval route again.

### When direct approval is enough

If the RM Leader creates the same assignment for the worker, the worker submits directly to the RM Leader for final approval. The application derives the shorter route from those two roles.
