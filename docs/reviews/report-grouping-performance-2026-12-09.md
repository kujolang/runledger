# Report grouping performance

RunLedger groups report rows by task in one pass and keeps the first-seen task order explicitly. Each group preserves the input run order. Previously, RunLedger discovered tasks by linear membership checks and then scanned all runs for each task.

Three alternating samples rendered a complete Markdown report for 1,150 synthetic runs across 135 tasks on Kujo 1.10.0 and Intel macOS. Against baseline 349fa4b9a34e6b46f5c62337211484a3b364332b, the median fell from 1,985.24 ms to 974.28 ms, a 50.9% reduction. All six 145,194-byte outputs had the same SHA-256 after fixing the generated timestamp. This workload measures rendering with receipts already in memory.

Both revisions passed the full test runner. The added regression case checks first-seen task ordering and stable order inside a repeated task. CLI integration and the runtime measurement reference passed.
