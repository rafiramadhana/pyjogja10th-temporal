# When Python Jobs Fail: Moving from Retries to Durable Execution

## 1.1: A withdrawal can succeed before a deposit

Withdrawal succeeds, then deposit times out. Running the transfer from the top could withdraw the money a second time.

**3 lines of code.** Counts include comments and exclude blank lines.

```python
# The simple version assumes both calls return normally.
withdrawal_id = act_withdraw(amount="10000.00", currency="IDR")
deposit_id = act_deposit(amount="10000.00", currency="IDR")
```

## 1.2: Retry slow calls within a deadline

**Can we retry just the deposit?**

Retry a timed-out call up to three total attempts, with backoff between attempts. Each call gets up to five seconds, and both steps share a 30-second deadline.

**34 lines of code (+31).**

```python
from datetime import datetime, timedelta, timezone
from time import sleep


# Allow up to three attempts, with exponential backoff between them.
def retry_step(action, deadline):
    for attempt in range(3):
        remaining = (deadline - datetime.now(timezone.utc)).total_seconds()
        if remaining <= 0:
            raise TimeoutError("transfer deadline exceeded")
        try:
            # Bound each call by five seconds and the time left for the transfer.
            return action(timeout=min(5, remaining))
        except TimeoutError:
            remaining = (deadline - datetime.now(timezone.utc)).total_seconds()
            if attempt == 2 or remaining <= 0:
                raise
            sleep(min(2**attempt, remaining))


# Both steps share one 30-second deadline.
deadline = datetime.now(timezone.utc) + timedelta(seconds=30)

withdrawal_id = retry_step(
    lambda timeout: act_withdraw(
        amount="10000.00",
        currency="IDR",
        timeout=timeout,
    ),
    deadline,
)
deposit_id = retry_step(
    lambda timeout: act_deposit(
        amount="10000.00",
        currency="IDR",
        timeout=timeout,
    ),
    deadline,
)
```

## 1.3: Save progress across restarts

**What if the process restarts while we’re trying to finish the deposit?**

Save each result and move the transfer from `started` to `withdrawn` to `completed`. After a restart, reload the original deadline and use the recorded withdrawal to continue at deposit. The storage helpers stand in for durable application storage.

**44 lines of code (+10).**

```python
from datetime import datetime, timezone
from time import sleep


# Allow up to three attempts, with exponential backoff between them.
def retry_step(action, deadline):
    for attempt in range(3):
        remaining = (deadline - datetime.now(timezone.utc)).total_seconds()
        if remaining <= 0:
            raise TimeoutError("transfer deadline exceeded")
        try:
            # Bound each call by five seconds and the time left for the transfer.
            return action(timeout=min(5, remaining))
        except TimeoutError:
            remaining = (deadline - datetime.now(timezone.utc)).total_seconds()
            if attempt == 2 or remaining <= 0:
                raise
            sleep(min(2**attempt, remaining))


# Load saved progress and the original deadline from durable storage.
# On the first call, storage creates the started state and a 30-second deadline.
state = load_transfer(request_id)
deadline = state["expires_at"]

if state["status"] == "started":
    withdrawal_id = retry_step(
        lambda timeout: act_withdraw(
            amount="10000.00",
            currency="IDR",
            timeout=timeout,
        ),
        deadline,
    )
    state["withdrawal_id"] = withdrawal_id
    state["status"] = "withdrawn"
    save_transfer(request_id, state)  # Persist progress before moving on.

if state["status"] == "withdrawn":
    deposit_id = retry_step(
        lambda timeout: act_deposit(
            amount="10000.00",
            currency="IDR",
            timeout=timeout,
        ),
        deadline,
    )
    state["deposit_id"] = deposit_id
    state["status"] = "completed"
    save_transfer(request_id, state)  # Persist progress before moving on.
```

## 1.4: Protect against duplicate effects

**What if the deposit went through before it timed out?**

Give each step a stable idempotency key so the external service can recognize a repeated request. The same protection applies if withdrawal succeeds and the process crashes before saving its result.

**48 lines of code (+4).**

```python
from datetime import datetime, timezone
from time import sleep


# Allow up to three attempts, with exponential backoff between them.
def retry_step(action, deadline):
    for attempt in range(3):
        remaining = (deadline - datetime.now(timezone.utc)).total_seconds()
        if remaining <= 0:
            raise TimeoutError("transfer deadline exceeded")
        try:
            # Bound each call by five seconds and the time left for the transfer.
            return action(timeout=min(5, remaining))
        except TimeoutError:
            remaining = (deadline - datetime.now(timezone.utc)).total_seconds()
            if attempt == 2 or remaining <= 0:
                raise
            sleep(min(2**attempt, remaining))


# Load saved progress and the original deadline from durable storage.
# On the first call, storage creates the started state and a 30-second deadline.
state = load_transfer(request_id)
deadline = state["expires_at"]

if state["status"] == "started":
    withdrawal_id = retry_step(
        lambda timeout: act_withdraw(
            amount="10000.00",
            currency="IDR",
            # Use the same key on every withdraw attempt for this transfer.
            idempotency_key=f"{request_id}:withdraw",
            timeout=timeout,
        ),
        deadline,
    )
    state["withdrawal_id"] = withdrawal_id
    state["status"] = "withdrawn"
    save_transfer(request_id, state)  # Persist progress before moving on.

if state["status"] == "withdrawn":
    deposit_id = retry_step(
        lambda timeout: act_deposit(
            amount="10000.00",
            currency="IDR",
            # Use the same key on every deposit attempt for this transfer.
            idempotency_key=f"{request_id}:deposit",
            timeout=timeout,
        ),
        deadline,
    )
    state["deposit_id"] = deposit_id
    state["status"] = "completed"
    save_transfer(request_id, state)  # Persist progress before moving on.
```

## 1.5: The same transfer with Temporal

**Temporal takes over retries and progress tracking.** The code goes from 3 lines for the happy path to 48 with manual recovery. The Temporal excerpt shows 3 lines: two Activity calls and a comment, with inputs and options prepared separately.

```python
# Wait for withdrawal to finish before starting deposit.
await workflow.execute_activity(act_withdraw, withdrawal_input, **activity_options)
await workflow.execute_activity(act_deposit, deposit_input, **activity_options)
```

Temporal also applies the configured per-attempt timeout. The Activities still need to protect external effects against duplicate requests.

**How does this transfer pick up where it left off after a crash?**

## 2.1: What makes execution durable?

Durable execution lets work continue after the process running it crashes.

- **Record progress** by saving each completed step and its result outside the running process.
- **Recover state** by reading the transfer record to see what’s already complete.
- **Resume work** from the next pending step.

| Participant | Role |
|---|---|
| Application system | Starts the transfer, polls for pending work, and runs the transfer steps. |
| Durable execution system | Coordinates the steps and determines what comes next from recorded progress. |
| Durable execution storage | Keeps the transfer record available after the process stops. |

## 2.2: How the transfer resumes

The diagram groups the code that starts the transfer and the processes that carry it out under **Application system**. The withdrawal result is a checkpoint in the transfer record. When a replacement process polls, the durable execution system reads that record and sees that deposit is still pending.

```mermaid
sequenceDiagram
    autonumber
    participant App as Application system
    participant System as Durable execution system
    participant Store as Durable execution storage
    App->>System: Initiate the transfer
    System->>Store: Create the transfer record
    Store-->>System: Transfer record created
    App->>System: Poll for pending work
    System->>Store: Read the transfer record
    Store-->>System: Withdrawal pending
    System-->>App: Run the withdrawal step
    App->>App: Withdraw funds
    App->>System: Report successful withdrawal
    System->>Store: Update the record with the withdrawal result
    Store-->>System: Withdrawal recorded as complete
    Note over App: An application process crashes
    Note over App: A replacement process starts
    App->>System: Poll for pending work
    System->>Store: Read the transfer record
    Store-->>System: Withdrawal complete, deposit pending
    System-->>App: Continue at deposit
    App->>App: Deposit funds
```

**How does Temporal do this?**

## 3.1: From manual recovery to Temporal

In Section 1, we wrote recovery logic around two calls. In Section 2, the saved withdrawal result showed us where to resume. Temporal records that result in Event History and uses Replay to recover the transfer’s progress.

The table is a reference for following up on the manual recovery example.

| Complexity | Description | How Temporal handles it |
|---|---|---|
| Retry | Retry rules and backoff. | Applies configured Retry Policies. |
| State machine | Track progress and transitions. | Restores state through Event History and Replay. |
| Idempotency | Prevent duplicate effects. | Reuses recorded results; external effects still need duplicate protection. |
| Timeout | Limit attempts and execution time. | Enforces configured timeouts. |
| Troubleshooting | Understand what went wrong. | Shows status and Event History in Temporal UI. |

## 3.2: Temporal core primitives

| Primitive | Role in the transfer |
|---|---|
| **Workflow** | Expresses durable execution in code. It coordinates withdrawal followed by deposit. |
| **Activity** | Performs one step, such as withdrawing or depositing funds. |
| **Worker** | Runs the Workflow and Activity code. |

## 3.3: Temporal architecture

The **Client** asks the **Temporal Service** to start the transfer Workflow. The Service schedules tasks, and the **Worker** polls a Task Queue and runs the code. As the Worker reports results, the Service records progress in Event History.

## 3.4: The transfer in Python

The Workflow awaits withdrawal before scheduling deposit. Each Activity has a 30-second Start-To-Close timeout and up to three attempts, including the initial attempt.

```text
demo/transfer/
├── activities.py
├── workflows.py
├── worker.py
└── starter.py
```

This version of `WfTransfer` shows the complete withdrawal and deposit path. `TransferInput` and `TransferResult` are defined in `workflows.py`.

```python
from datetime import timedelta

from temporalio import workflow
from temporalio.common import RetryPolicy

from activities import DepositInput, DepositResult, WithdrawalInput, WithdrawalResult, act_deposit, act_withdraw


@workflow.defn
class WfTransfer:
    @workflow.run
    async def run(self, transfer: TransferInput) -> TransferResult:
        withdrawal: WithdrawalResult = await workflow.execute_activity(
            act_withdraw,
            WithdrawalInput(
                request_id=transfer.request_id,
                amount=transfer.amount,
                currency=transfer.currency,
            ),
            start_to_close_timeout=timedelta(seconds=30),
            retry_policy=RetryPolicy(maximum_attempts=3),
        )

        deposit: DepositResult = await workflow.execute_activity(
            act_deposit,
            DepositInput(
                request_id=transfer.request_id,
                amount=transfer.amount,
                currency=transfer.currency,
            ),
            start_to_close_timeout=timedelta(seconds=30),
            retry_policy=RetryPolicy(maximum_attempts=3),
        )

        return TransferResult(
            withdrawal_id=withdrawal.withdrawal_id,
            deposit_id=deposit.deposit_id,
            amount=deposit.amount,
            currency=deposit.currency,
            status=deposit.status,
        )
```

In `activities.py`, `@activity.defn` marks the withdrawal and deposit functions as Activities. Their input and result types are defined in the same file, and both dummy results are visible in Temporal UI.

```python
from temporalio import activity


@activity.defn
async def act_withdraw(request: WithdrawalInput) -> WithdrawalResult:
    return WithdrawalResult(
        withdrawal_id=f"withdrawal-{request.request_id}",
        amount=request.amount,
        currency=request.currency,
    )


@activity.defn
async def act_deposit(request: DepositInput) -> DepositResult:
    return DepositResult(
        deposit_id=f"deposit-{request.request_id}",
        amount=request.amount,
        currency=request.currency,
        status="COMPLETED",
    )
```

In `worker.py`, `Worker` registers the Workflow and both Activities. The excerpt uses the configured Client and Task Queue. `worker.run()` starts polling for tasks.

```python
from temporalio.worker import Worker

from activities import act_deposit, act_withdraw
from workflows import WfTransfer


worker = Worker(
    client,
    task_queue=task_queue,
    workflows=[WfTransfer],
    activities=[act_withdraw, act_deposit],
)
await worker.run()
```

## 3.5: Replay: How Temporal resumes the transfer

One execution of `WfTransfer` spans two Worker processes. Worker 1 finishes withdrawal and crashes after Temporal records the result. Worker 2 replays the Workflow code against Event History, reuses the withdrawal result, and completes the same Workflow Run.

```mermaid
sequenceDiagram
    autonumber
    participant Worker1 as Temporal Worker 1
    participant Server as Temporal Service
    participant Worker2 as Temporal Worker 2
    Server->>Server: Record Workflow Execution Started
    Server->>Server: Schedule the first Workflow Task
    Worker1->>Server: Poll the Task Queue for a Workflow Task
    Server-->>Worker1: Start the Workflow Task
    Worker1->>Server: Complete the Workflow Task and request act_withdraw
    Server->>Server: Schedule the withdrawal Activity Task
    Worker1->>Server: Poll the Task Queue for an Activity Task
    Server-->>Worker1: Start act_withdraw
    Worker1->>Server: Finish act_withdraw and report the result
    Server->>Server: Record withdrawal in Event History and schedule a Workflow Task
    Note over Worker1: Worker 1 crashes
    Worker2->>Server: Poll the Task Queue for a Workflow Task
    Server-->>Worker2: Start the Workflow Task with Event History
    Worker2->>Worker2: Replay WfTransfer and reuse the withdrawal result
    Worker2->>Server: Complete the Workflow Task and request act_deposit
    Server->>Server: Schedule the deposit Activity Task
    Worker2->>Server: Poll the Task Queue for an Activity Task
    Server-->>Worker2: Start act_deposit
    Worker2->>Server: Finish act_deposit and report the result
    Server->>Server: Record deposit in Event History and schedule a Workflow Task
    Worker2->>Server: Poll the Task Queue for the final Workflow Task
    Server-->>Worker2: Start the final Workflow Task
    Worker2->>Server: Finish WfTransfer and return the transfer result
    Server->>Server: Record Workflow Task Completed
    Server->>Server: Record Workflow Execution Completed
```

| Worker action | Event History event |
|---|---|
| - | Workflow Execution Started |
| - | Workflow Task Scheduled |
| Worker 1 polls for a Workflow Task | Workflow Task Started |
| Worker 1 starts running `WfTransfer` | - |
| Worker 1 finishes the Workflow Task. `WfTransfer` waits for `act_withdraw`. | Workflow Task Completed → Withdrawal Activity Task Scheduled |
| Worker 1 polls for an Activity Task | Withdrawal Activity Task Started |
| Worker 1 finishes `act_withdraw` and reports the result | Withdrawal Activity Task Completed → Workflow Task Scheduled |
| Worker 1 crashes after Temporal records the withdrawal result | - |
| Worker 2 polls for a Workflow Task | Workflow Task Started |
| Worker 2 replays `WfTransfer` and reuses the saved `act_withdraw` result | - |
| Worker 2 finishes the Workflow Task. `WfTransfer` waits for `act_deposit`. | Workflow Task Completed → Deposit Activity Task Scheduled |
| Worker 2 polls for an Activity Task | Deposit Activity Task Started |
| Worker 2 finishes `act_deposit` and reports the result | Deposit Activity Task Completed → Workflow Task Scheduled |
| Worker 2 polls for a Workflow Task | Workflow Task Started |
| Worker 2 finishes `WfTransfer` and returns the transfer result | Workflow Task Completed |
| - | Workflow Execution Completed |

Finishing a **Workflow Task** ends one turn of running the Workflow code. Finishing **`WfTransfer`** ends the transfer.

## 4.1: Automatic Activity retry

Run `./demo/transfer/demo_activity_retry.sh` and open the printed Workflow ID in Temporal UI. The script sets the failure counter to `2`, and the Workflow allows three total deposit attempts. [demo/transfer/demo_activity_retry.sh#L10](demo/transfer/demo_activity_retry.sh#L10) · [demo/transfer/workflows.py#L58](demo/transfer/workflows.py#L58)

The helper reads the counter from a file. Each time the counter is positive, it decrements the counter and tells the Activity to simulate a failure.

[demo/transfer/activities.py#L51](demo/transfer/activities.py#L51)

```python
failures_left = int(remaining)
if failures_left <= 0:
    return False

marker.write_text(str(failures_left - 1))
return True
```

The deposit Activity reports a retryable error on the first two attempts. On attempt three, the counter is zero and deposit succeeds. Show the two failures in the script output and the successful third attempt in Temporal UI.

[demo/transfer/activities.py#L80](demo/transfer/activities.py#L80)

```python
if _should_simulate_failure(request.failure_marker):
    print("Simulated retryable deposit failure", flush=True)
    raise ApplicationError(
        "Simulated deposit service failure",
        type="SimulatedDepositFailure",
        non_retryable=False,
    )
```

**What to highlight**

- Point to the counter starting at `2` and show the two simulated deposit failures in the terminal.
- Show `maximum_attempts=3`, which allows one initial attempt and two retries.
- In Temporal UI, show deposit succeeding on attempt three and the Workflow completing.

## 4.2: Fix the deposit bug and Reset

Run `./demo/transfer/demo_ui_reset.sh` and open the printed Workflow ID in Temporal UI. Deposit fails on all three attempts for amount `"0.00"`, so the Workflow closes as Failed. Show the successful withdrawal and failed deposit.

**Before the fix**

[demo/transfer/activities.py#L76](demo/transfer/activities.py#L76)

```python
if request.amount == "0.00":
    raise ApplicationError("Simulated zero-amount deposit failure", type="SimulatedDepositFailure")  # BUGGY
    # pass  # OK: continue to the normal deposit path
```

**After the fix**

[demo/transfer/activities.py#L76](demo/transfer/activities.py#L76)

```python
if request.amount == "0.00":
    # raise ApplicationError("Simulated zero-amount deposit failure", type="SimulatedDepositFailure")  # BUGGY
    pass  # OK: continue to the normal deposit path
```

When prompted, comment out `BUGGY` and uncomment `OK` in `activities.py`. Save and press Enter to restart the Worker with the fix.

In the failed Run, choose **Reset** and select Event ID `10` (`WorkflowTaskCompleted`), after withdrawal completed and before deposit was scheduled. Confirm the Reset and press Enter in the terminal. In the UI, show the new Run ID, the preserved withdrawal result, and the completed deposit.

**What to highlight**

- Show that withdrawal completed and that the deposit bug exhausted all three attempts.
- Show the `BUGGY` / `OK` line swap and restart the Worker to load the fix.
- After Reset, compare the Run IDs and point out the preserved withdrawal result and successful deposit in the new Run.
