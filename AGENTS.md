# creative-current-platform maintenance

Before edits, read CLAUDE.md and follow its project rules. Read PRODUCT.md, relevant project documentation and any nested AGENTS.md. Check GitHub branches, open PRs and authorized Notion tasks for work already underway.

Read PRODUCT.md and DESIGN.md. Respect milestone gates. Run guard tests and check mobile previews.

Use GitHub as the source of truth. Work on separate task branches. Preserve existing functionality and minimize AI and infrastructure costs. Keep credentials and customer data out of commits, logs and reports. Obtain owner approval for new paid services.

Run relevant automated checks and review an isolated Vercel preview for website changes. Verify the hosting target before pushing. Report changes, test results, gaps and rollback steps. Require explicit owner approval before merging or changing production.

Review both `cc-office` and `cc-sites` previews on Vercel. Confirm font compilation in the sites build and run the Convex outbox, demo and walkthrough suites before approving changes. Verify that the preview SHA matches the proposed commit and that the target is non-production. If author verification fails, use an authenticated GitHub commit and retain Vercel access controls.
