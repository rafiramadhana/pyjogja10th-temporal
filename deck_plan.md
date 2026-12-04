# When Python Jobs Fail: Moving from Retries to Durable Execution

Introduce durable execution and Temporal to Python developers through a two-step withdrawal and deposit example.

## Background

The audience is Python developers who are new to Temporal. The talk starts with the recovery code a transfer needs, introduces durable execution as a recovery model, and shows how Temporal implements it.

The slot is 30 minutes, including a 3-minute buffer and 3 minutes for Q&A. Start the local Temporal Service and open Temporal UI before the talk.

## Talk timing

| Part | Time | Share |
|---|---:|---:|
| The failure problem | 6 minutes | 20% |
| Durable execution | 6 minutes | 20% |
| Temporal | 6 minutes | 20% |
| Automatic Activity retry demo | 2 minutes | |
| Fix and Reset demo | 4 minutes | 20% across both demos |
| Buffer | 3 minutes | 10% |
| Q&A | 3 minutes | 10% |

## Outlines

```text
Outlines/
├─ The failure problem/
│  ├─ A withdrawal can succeed before a deposit
│  ├─ Retry slow calls within a deadline
│  ├─ Save progress across restarts
│  ├─ Protect against duplicate effects
│  └─ The same transfer with Temporal
├─ Durable execution/
│  ├─ What makes execution durable?
│  └─ How the transfer resumes
├─ Temporal/
│  ├─ From manual recovery to Temporal
│  ├─ Temporal core primitives
│  ├─ Temporal architecture
│  ├─ The transfer in Python
│  └─ Replay: How Temporal resumes the transfer
└─ Live demos/
   ├─ Automatic Activity retry
   └─ Fix the deposit bug and Reset in Temporal UI
```

### Section Details

| Section | Subsection | Description |
|---|---|---|
| The failure problem | A withdrawal can succeed before a deposit | Open with withdrawal succeeding and deposit timing out. Show the two calls and ask what happens if we run them both again. |
|  | Retry slow calls within a deadline | Retry the deposit with backoff and a deadline shared by both calls. |
|  | Save progress across restarts | Restart during deposit recovery. Use the recorded withdrawal and original deadline to continue. |
|  | Protect against duplicate effects | Consider a deposit that went through before it timed out. Add stable keys for both steps to protect against repeating an operation whose result wasn’t recorded. |
|  | The same transfer with Temporal | Lead with Temporal taking over retries and progress tracking. Use the 3-line happy path, 48-line manual recovery example, and 3-line Temporal excerpt to support it. Ask how the transfer resumes after a crash. |
| Durable execution | What makes execution durable? | Introduce three features: record progress, recover state, and resume work. Describe the roles of the application system, durable execution system, and durable execution storage. |
|  | How the transfer resumes | Show the system reading the transfer record after each poll. The first read shows withdrawal pending. After a crash, the second read shows withdrawal complete and deposit pending. End by asking how Temporal does this. |
| Temporal | From manual recovery to Temporal | **30 sec.** Link the recovery code in Section 1 and the saved withdrawal in Section 2 to Event History and Replay. Keep the comparison table handy for rehearsal. |
|  | Temporal core primitives | **1 min.** Explain Workflow, Activity, and Worker using the transfer. Introduce the Workflow as how developers express durable execution in code. |
|  | Temporal architecture | **1 min.** Follow the Client starting the Workflow, the Worker polling a Task Queue, and the Temporal Service recording progress. |
|  | The transfer in Python | **1 min 30 sec.** Show the file tree, the complete transfer path in `WfTransfer`, both Activities, and Worker registration. Use ordinary imports and save the demo controls for the live scenarios. |
|  | Replay: How Temporal resumes the transfer | **2 min.** Show one Workflow Run spanning two Worker processes. Worker 1 completes withdrawal and crashes after the result is recorded. Worker 2 replays, reuses the withdrawal result, and finishes the transfer after deposit. |
| Live demos | Automatic Activity retry | Show deposit fail twice and succeed on attempt three. Point out the attempt count in the UI. |
|  | Fix the deposit bug and Reset in Temporal UI | Swap the two marked lines live, restart the Worker, and Reset. Show the new Run ID, preserved withdrawal result, and completed deposit. |

## Preparation

### The failure problem

**Action Items**
- Use the six-minute slot to follow one transfer where withdrawal succeeds and deposit times out.
- Show the full cumulative snippets. Highlight the retry helper and time limits in 1.2, the saved results and deadline in 1.3, and the two idempotency keys in 1.4. Show each total and increase, counting comments and excluding blank lines.
- End with what Temporal takes over, then show the counts as supporting evidence. Save the Workflow and Activity walkthrough for Section 3.
- Use the Temporal comparison table to show where troubleshooting fits.

**Key Takeaways**
- A process can fail after an earlier step succeeded.
- Retrying the entire transfer could repeat the withdrawal.
- Safe recovery adds progress tracking, retry rules, time limits, and duplicate protection.

### Durable execution

**Action Items**
- Introduce the three features and the three roles in the first slide.
- On the second slide, use one participant for the code that starts the transfer and the processes that run it. At the crash, ask what survives. Show a replacement process polling and the system using the withdrawal checkpoint to identify deposit as the next step.
- Close by asking how Temporal does this. Explain Task Queues, Event History, and Replay in Section 3.

**Key Takeaways**
- **Record progress** by saving each completed step and its result outside the running process.
- **Recover state** by reading the transfer record to see what’s already complete.
- **Resume work** from the next pending step.

### Temporal

**Action Items**
- Open by linking the manual recovery code and the saved withdrawal to Temporal.
- Introduce the three primitives, then trace the Client, Service, and Worker roles. In the Python examples, point to the imports and two ordered Activity calls, then show the `@activity.defn` decorator and Worker registration.
- Finish with the Replay diagram and use the event table for rehearsal. Highlight when each Worker finishes a task and when Worker 2 finishes `WfTransfer` itself.

**Key Takeaways**
- A Workflow expresses durable execution in code. The Client starts it, the Workflow coordinates Activities, and a Worker runs both kinds of code.
- Workers poll Task Queues for work. Event History records Workflow progress.
- Replay lets a replacement Worker rebuild state and reuse completed Activity results within the same Workflow Run.

### Live demos

**Action Items**
- Start the service ahead of time and open Temporal UI.
- Rehearse the automatic retry demo in two minutes and the live fix and Reset in four minutes.
- Rehearse one successful Reset before the talk and bookmark its completed Run in the UI. Restore the buggy line for the live demo. If live Reset stalls, switch to the prepared Run and show the new Run ID and the preserved withdrawal.

**Key Takeaways**
- A transient Activity failure can recover automatically.
- A code bug can exhaust Activity retries and fail the Workflow.
- After a fix, Reset starts a new Run and can preserve previously completed work.
