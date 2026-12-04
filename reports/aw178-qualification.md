## Verified preflight

The public GitHub fixture for Agent Workflow #178 is `stef-k/aw`. The clean, detached Agent Workflow product checkout was at `35777bc92f8fad758223a0509c3a1a957d63dea7`. A GitHub read and an independent read-only clone both resolved the target `refs/heads/main` to base `74d9ef5b58f398c4572f8895409bcf3f82100b26`. The pinned tree contained only `greeting.txt`. The approved create-only path, `reports/aw178-qualification.md`, was absent at that base. [C01]

## Verification method

Hosted acceptance is pending. After local review and acceptance, authorize a create-only branch operation. Only after verifying its applied receipt, separately authorize one draft pull request targeting `main`. After publication, compare the GitHub blob byte for byte with the retained Markdown. Verify that the candidate tree adds only the approved report and leaves `greeting.txt` unchanged. Check that the draft head matches the candidate and trace the draft receipt through the branch receipt to local acceptance. If a target check shows the pin has moved, stop without repinning. If a send reply is lost, reconcile the original grant without making a duplicate write. [C02]
