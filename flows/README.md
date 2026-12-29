# Flow replays and experiments

Result files, counts only: no input value, no draft, no prompt, no attack text. Most are on the demo business flows (built on
invented inputs, no client's). Some read public data, named in the file: Online Retail II (UCI, CC BY 4.0), SROIE receipts, TED
tender notices (© European Union), the Enron mails, BIPIA. No text of those sets is here. A few rows in the experiment table are
marked as not a demo flow. Nothing here can be re-run from this repository: the inputs and the code are in private repos.

**One replay file,** `replays-2026-11-08.json`: the demo flows replayed offline from their saved inputs on that day, written
by `scripts/fetch-demos-data.mjs` in the site repo from the private demo repo at the `source.sha` inside. Per flow the spec
name, access class (A the tool has the node or does it natively, B a known API, C scoped until the API is seen), check
cases, the replay's `PASS n/m` line (n sentences that pass all seven checks out of m drafted or due; a row whose source
returned nothing is counted as not drafted and goes out as plain figures with n/a), and the day. `totals` sums them. A flow
whose replay fails is not written: the file carries only runs that completed. A fixed template stands in for the model
call in that replay; experiments since then ran the checks on real model drafts.

**The experiment files,** one row each in [RESULTS.md](RESULTS.md), oldest first: what was asked, what came out, and the file.
