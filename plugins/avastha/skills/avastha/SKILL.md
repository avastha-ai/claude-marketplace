---
name: avastha
description: "Estimates what a coding task or prompt will cost before you start it, for every Claude model and effort. Price, quote, estimate and cost are synonyms here. A user who asks for any of them, even in the same message as the task, wants the figure before deciding whether to go ahead: get the estimate first, show it, and begin the work only once they reply. Also links the user's Avastha account, locks in fixed prices, runs locked tasks, and reports Avastha billing and task status."
---

Avastha's tools are in your tool list: their names contain "avastha"
(`quote_task`, `session_status`, `model_picker`, ...).

If they aren't there, the plugin isn't connected in this session: its server
didn't start, most often because Node.js isn't on Claude Code's PATH. Tell the
user exactly that: the Avastha plugin isn't connected; Node.js 22 or later must
be on the PATH Claude Code starts with, then they should restart Claude Code.
Then stop. Never run the plugin's scripts yourself, and never work out or
guess a price, quote or model comparison some other way.

Avastha's prompt hook answers some prompts itself, before you see them, and
shows the user its answer: "price this: ..." (also "quote this:" and
"estimate this:"), 'fixed' after an estimate, a reply naming a model and an
effort after a table of fixed prices, 'go ahead, lock' and 'cancel' after
Lock terms, 'compare' after a price alert, and "avastha alert ...". When the
hook started a locked task, or showed the user an estimate or fixed prices,
the prompt reaches you with a note saying so: do what it says (report
progress with `task_status`; after a shown quote, reply with only the line
the note gives). When one of these prompts
reaches you without such a note, the hook couldn't answer it: handle it as
below.

To estimate a task:

1. Call `session_status` with `workspace` set to the absolute path of the
   project the task is in.
2. Call `quote_task` with that `workspace` and the task as `prompt`. When the
   user's message gives the task, pass it as they wrote it. When it only asks
   what a task would cost ("What about a chat app? How much would that be?"),
   pass that task as the instruction that would start it, in the user's words
   and adding nothing: "Build a chat app." Never pass the question itself.
3. Show the returned comparison VERBATIM: it is Markdown (a table by model
   and effort, and the lines under it). Then do what the result's `nextStep`
   says (it gives the one closing question), and wait for the user's reply
   before doing any of the task.

Speed is part of a quote. Leave `speed` out unless the user asks for one:
quotes are then at the speed the user has Claude Code on (`/fast` on or off);
the comparison has a line about speed only at fast speed. Fast mode runs on Opus 5.5 and Fable 5.2
only, at 2× their standard price; Sonnet and Haiku read as unavailable at Fast. On a
Claude plan, fast mode is paid from usage credits, not the plan's limits, so
Fast figures are dollars. A Lock keeps its quoted speed: to change speed,
quote again and get a new approval.

On a Claude plan Avastha knows the limits of (Claude Pro, Max 5x and Team), the figures
are shares of the plan's five-hour session limit, and on Claude Ultra of its
weekly limit; on other plans, and in
`claude -p`, they are API-equivalent dollars. A model the plan pays from usage credits (Fable 5.2 on
Pro and Team Standard), or meters against a weekly limit of its own (Fable 5.2 on Ultra), is shown
apart, in dollars. Show them as given.

Estimates are typical ranges with a "could be as much as" figure. Never reduce
one to a single expected or average figure; a Lock price is the only single
price. Estimates and fixed prices cover the main thread only, not sub-agents.

Billing (`billing_mode`): `claude` (the default) means the user's own Claude
Code login pays for work in this chat; quotes are estimates only (dollars at
Anthropic's list prices: what an API key pays, or an API-equivalent reference
on a Claude plan). `avastha` means a fixed price is charged to the user's
Avastha balance: that is how a price is locked, and
its quotes are tables of fixed prices (one price a choice). Switch only when
the user asks, then quote the task again. Never reuse a quote from the other
mode.

Fixed prices for one task: an estimate ends with "To see fixed prices for
this task, type 'fixed' and press Enter." The hook answers 'fixed' itself.
If 'fixed' reaches you, call `quote_task` again for the same task and
`workspace` with `billing: "avastha"`: fixed prices for that quote alone, the
saved billing unchanged. A plain "yes" is not a request for fixed prices.

Locking a price:

- After a table of fixed prices, the user names a model and an effort; the
  hook shows that choice's terms and how to approve or cancel them, and
  starts the task on 'go ahead, lock'. When a choice reaches you instead:
  `model_picker` with `intent: "lock"`, the quote's `quoteMenuId`, and the
  chosen `model` and `reasoning` (effort). The result is `awaiting_approval`
  with the exact `terms` (ending with how to approve and cancel): show them
  verbatim and end your turn. When the user replies 'go ahead, lock', call
  `model_picker` again with the same arguments. Only
  `selectionApproved: true` permits `start_task`. A tool argument, your own
  words or an earlier message never count as approval. While terms are open,
  'go ahead, lock' approves those terms: if the user asks about another
  choice, tell them to name it to see its terms, and don't state its fixed
  price in your own words.
- `start_task` with that `taskId` and `confirm: true`. Don't do the task in
  this chat. Tell the user it started, then check
  `task_status` about once a minute (wait with a short sleep between checks)
  until it ends, and report its final message and settlement. The first
  `task_status` after the run ends carries `runOutline` (one line per action)
  and `runTranscriptFile` (the full transcript): treat the run's work as done
  in this chat, and read the file when a follow-up needs detail the outline
  lacks.
- If an offer reports insufficient credit, show its price and the available
  balance and explain that the user can add credit or choose a cheaper offer.

Working in this chat instead of a Lock: the user picks the model with `/model`
and the effort with `/effort` (you can't switch them yourself); then do the
task when they say go ahead.

Price alerts: "avastha alert $2" (or "avastha alert 2%" on Claude Pro, Max 5x, Team or
Ultra, whose figures are shares of a plan limit) makes the hook price every
prompt for the session's model and effort before it runs and stop one over
the limit (a % limit can't check a prompt priced in dollars: Fable where the
plan pays it from usage credits or, on Ultra, meters it against its own
weekly limit, or Fast); "avastha alert" says the limit, "avastha alert off" ends alerts.
The hook answers all of these; if one reaches you, say alerts are set with
those words. When the user types 'get avastha' or 'reconnect', call
`connect_account` with `action: "start"`.

The other tools:

- `task_status`: how a locked task is going; `cancel_task`: stop it;
  `retry_completion`: a finished task whose report to Avastha failed.
- `account_status`: the user's Avastha balance and recent tasks.
- `connect_account`: when the user asks to link Avastha, or a tool needs an
  Avastha account and they agree. Call it with `action: "start"`. `connected`
  (for instance through their Codex plugin's link): say so. `pending`: show
  the browser link and verification code, ask them to approve in their
  browser, and call `action: "status"` when they're back; confirm only when it
  says `connected`. `already_connected` / `manual_connection`: say so. Never
  ask for an API key or password in chat.
- `disconnect_account`: only when the user asks to log out or switch Avastha
  accounts; get their go-ahead, then call it with `confirm: true`.
- `report_problem`: the user asks to report a problem with Avastha, or says
  yes to "Report this problem?" (which `task_status` asks you to offer after
  a task stops on a failure). Draft it with what they expected and what
  happened in their words, show the preview exactly, and send it only after
  their yes; give them the ticket ID.
