# Operations

## Daily Use

1. Paste a job URL.
2. Pick priority.
3. Start the job.
4. Wait for lead research to finish.
5. If the job reaches `waiting_for_clay`, wait for Clay Work Email.
6. Refresh until contacts are ready.
7. Continue pipeline.
8. Review the draft and LinkedIn note.
9. Approve, revise, or reject.
10. Real email sends only after approval and due time.
11. Send LinkedIn manually.

## Scheduler

The lead research scheduler is backup. It should run every 15 minutes and call one worker tick.

The worker should:

* claim one queued job
* exit if another worker is active
* reset stale running jobs
* clear `last_error` on a new claim
* write useful errors to `Jobs` and `Logs`

## SendQueue

SendQueue is approval gated.

Recommended states:

* `approved_waiting_real_send`
* `queued`
* `sent`
* `send_error`
* `real_send_blocked`

The scheduler can process due rows. It should not approve rows.

## Manual LinkedIn

LinkedIn is stored as a manual action. The system can prepare the text. A person sends it.

