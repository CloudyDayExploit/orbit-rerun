# Daily anchor run — 2026-12-31 04:20 PT (Y = 2026-12-30 UTC)

## Headline: 2026-12-30 anchor MISSED — chain gap day
- anchor_daily.py 2026-12-30: node close-day returned {"day":"2026-12-30","batches":[],"daily_root":null}; script then failed FileNotFoundError anchors/2026-12-30/daily_root.txt.
- Verified on node (137.220.40.228) and local mirror: ZERO entries with ts 2026-12-30 and ZERO batches for 2026-12-30. Entries go 2026-12-29 (66, last seq 3535) -> 2026-12-31 (56+). Dec 30 UTC appends evidently stayed on the destroyed old node and did not survive the Dec 30 cutover delta rsync.
- No daily root exists for 2026-12-30, so: no OTS stamp, no git witness for that day, step 3 receipts entry skipped (no ots_status/witness to summarize). NOT a root-change defect.
- Live /api/root/latest correctly shows 2026-12-29 as latest root.

## Recovered: 2026-12-29 (missed Dec 30 run, node unreachable then)
- close-day: batches 2026-12-29T00..T13 (14 batches), daily_root b83870844e6f77885eb76137525417c39359aa3f886ecdb2aa097db538518970 — identical across 4 separate close-day runs (closed-period rule held).
- OTS: stamped 2026-12-31T12:21:58Z calendar_attested, upgraded same run to bitcoin_attested, block 982456, proof_sha256 7af1591ce6625d065d35c968bcbdd4135dfe4f9a96ff7254b8ea3bd4b8359578.
- Git witness: commit a6f75b494b37be9d32bc37db2f094e14ada1dc89 (CloudyDayExploit/orbit-rerun, orbit-network-chain/).
- Artifacts pushed back to node store/anchors/2026-12-29/ (proof, ots_status, witness verified on node).

## Upgrade watch
- 2026-12-28 (root 9dfe8cf0...): OTS upgrade re-attempted 2026-12-31T16:48Z — proof unchanged (sha 09250710...), still calendar_attested, no bitcoin heights yet. last_checked updated locally + on node. A full anchor_daily re-run for 2026-12-28 was SIGTERM-killed by a runtime restart during the witness phase; the direct OTS upgrade check above supersedes it for state.
- 2026-12-29 newly reached bitcoin_attested this run (see above).

## Verify + deploy
- Mirror rsync from new node OK. orbit-ledger-verify.py: PASS — 3612 entries, 659 batches, 31 daily roots.
- build_site + Pages deploy OK (b7d5c44d.orbit-network-chain.pages.dev). ledger.chyp.ai/api/root/latest: day 2026-12-29, root b8387084..., head_seq 3611, ots bitcoin_attested 982456, witness a6f75b49.

## Tooling fixes made this run (anchor_daily.py)
- SSH/SCP/rsync now pass UserKnownHostsFile=~/.ssh/known_hosts_node2 (same pattern as global/run_global.py). Root cause: VM replacement wipes /root/.ssh, so default known_hosts lost the new node's key and every ssh failed "Host key verification failed". BODY's step-3 IP 137.220.43.5 is stale — node is 137.220.40.228 per script + cutover.
- git_witness: blob POSTs retry 5x with backoff; tree and commit POSTs retry 5x. Transient empty ({}) GitHub responses killed two witness attempts before this fix; with retries the witness completed (2 blob retries absorbed).
- push_anchor_artifacts_back SCP timed out once after witness success; artifacts pushed manually and verified on node.

## Receipts entry (step 3)
- Skipped for Y=2026-12-30: no anchor exists for that day (see headline). No ledger.anchor entry appended.
