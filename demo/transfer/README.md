# Withdrawal and Deposit Demo

This demo runs a dummy withdrawal followed by a dummy deposit. It performs no real banking operations. The Workflow and Activity payloads are dataclasses displayed as JSON objects in Temporal UI. Regular scenarios use amount `"10000.00"` in `"IDR"`; the Reset scenario uses `"0.00"` to trigger a code-level failure.

## Files

```text
transfer/
├── activities.py                 # Dummy act_withdraw and act_deposit Activities
├── workflows.py                  # WfTransfer, object payloads, and retry settings
├── worker.py                     # Registers WfTransfer and both Activities
├── starter.py                    # Starts a uniquely identified Workflow
├── test_activities.py            # Checks success and simulated failures
├── demo_lib.sh                   # Shared script helpers and cleanup
├── demo_activity_retry.sh        # Fails deposit twice, then succeeds
├── demo_ui_reset.sh              # Fails on 0.00, reloads fixed code, then resets
└── README.md                     # Runbook for the demo and scripts
```

## Requirements and configuration

Start the local Temporal Service with [`../start_server.sh`](../README.md#start-the-local-temporal-service) and open <http://localhost:8233>. The scripts use `localhost:7233` by default. They also require the Temporal CLI, the shared `../env/` Python environment, Bash, and the standard `timeout` command for the UI Reset walkthrough.

The Workflow has no Retry Policy, a 10-second Workflow Task timeout, no Workflow Run timeout, and a 1-hour Workflow Execution timeout. Both Activities use `RetryPolicy(maximum_attempts=3)` and a 30-second Start-To-Close timeout. Three maximum attempts means one initial attempt and up to two retries. No Activity Schedule-To-Close timeout is set. See the [retry and timeout reference](../retry-and-timeout.md) for details.

## Run the regular demo

In one terminal, start the Worker:

```bash
cd demo/transfer
../env/bin/python worker.py
```

In another terminal, start a Workflow:

```bash
../env/bin/python starter.py
```

The starter prints its Workflow ID before waiting for the result. In Temporal UI, inspect the Workflow and Run IDs, the completed withdrawal followed by deposit, and the object inputs and results. The Worker prints a new random identity each time it starts.

### Names in Event History

| Name | Example | Where to find it |
|---|---|---|
| Client identity | `client:rafi@pyjogja10th` | `identity` on Workflow Execution Started identifies the starter. |
| Worker identity | `worker:brave-penguin-159` | `identity` on Workflow Task Started or Activity Task Started identifies the Worker that picked up the task. |
| Task Queue | `queue:transfer-task-queue` or `queue:transfer-demo-retry-5149` | `taskQueue.name` on Workflow Execution Started shows the queue the starter and Worker share. Each script uses its scenario and process ID in the queue name. |

## Talk scenario scripts

Run each script from the project root. Each script starts its own Worker and Workflow, stores its marker and logs in a temporary directory, and removes the temporary files and any Worker it started when it exits. Start the Temporal Service once before running the scenarios.

| Script | Purpose | Command | Approximate talk time |
|---|---|---|---:|
| `demo_activity_retry.sh` | Fail deposit twice, then show success on the third attempt. | `./demo/transfer/demo_activity_retry.sh` | 2 minutes |
| `demo_ui_reset.sh` | Exhaust retries on `0.00`, swap the marked code lines, restart the Worker, then Reset in Temporal UI. | `./demo/transfer/demo_ui_reset.sh` | 4 minutes |
| `demo_lib.sh` | Shared helper sourced by both scripts. It manages processes, logs, and temporary cleanup. | Sourced by the scenario scripts. | Included above |

### Automatic Activity retry

1. Run `./demo/transfer/demo_activity_retry.sh` and locate the new Workflow in Temporal UI.
2. Point out the two simulated deposit failures in the script output.
3. Show the deposit's final attempt number, result, and the Workflow's completed status in Temporal UI.

Allow 2 minutes including explanation. The script itself usually takes several seconds.

### Exhausted retries and manual UI Reset

1. Run `./demo/transfer/demo_ui_reset.sh`. It starts the Workflow with amount `"0.00"`; the marked guard makes deposit fail on all three attempts.
2. Find the printed Workflow ID in Temporal UI. Show the completed withdrawal and the exhausted deposit failure.
3. The script stops its Worker. In `activities.py`, comment out the `BUGGY` line and uncomment the `OK` line within the `"0.00"` guard. Save the file.
4. Press Enter. The script restarts the Worker so it loads the fix.
5. In the Workflow details page, choose **Reset**. For this demo, select Event ID `10` (`WorkflowTaskCompleted`), after withdrawal completed and before deposit ran. Confirm the event and surrounding history, add a reason such as `Fix zero-amount deposit handling`, then submit Reset.
6. Press Enter in the terminal. The script waits for the reset Run to complete and prints its result.
7. Show that the Workflow ID is the same, the Run ID changed, withdrawal progress was preserved, and deposit completed in the new Run.

Allow 4 minutes including the edit and UI walkthrough. Restore the `BUGGY` line and comment out the `OK` line before another rehearsal or live demo. Press Ctrl+C to exit the script and clean up its Worker and temporary files if you switch to the fallback.

### Prepare the Reset fallback

1. Complete one Reset rehearsal on the persistent local server started with `./demo/start_server.sh`.
2. Open the completed Reset Run in the UI and bookmark its URL. Record the failed Run ID so you can show that it changed, then restore the buggy code for the live demo.
3. If live Reset stalls, open the bookmarked Run and show the new Run ID, the completed withdrawal already in its history, and the completed deposit.

## Run activity checks

From `demo/`, run the focused Activity checks:

```bash
env/bin/python -m unittest discover -s transfer -p 'test_*.py'
```
