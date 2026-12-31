# Index
| Case | Claim | Log |
|---|---|---|
| hash_lookup | by hash | logs/run.log:2 |
| ledger_range | range bounds | logs/run.log:3 |
| validated_flag | validated | logs/run.log:4 |
| meta_present | meta | logs/run.log:5 |
| not_found | txnNotFound | logs/run.log:6 |
| entry_consistent | tx vs entry | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_tx.py; sha256sum -c MANIFEST.sha256
