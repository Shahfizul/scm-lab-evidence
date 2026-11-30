

\# Session 2 Reflection

\## GitHub Collaboration, Pull Requests and Change Control



\### Q1. How do Issues and pull requests together support change control?



Issues document the reason for a requested change, its expected result and acceptance criteria. Pull requests provide a controlled mechanism for proposing, reviewing and merging the changes implemented to address an Issue. In this activity, I linked pull request #2 to Issue #1 using the closing keyword "Closes #1", which automatically closed the Issue after the merge. This establishes traceability between the original request, implementation, review and final result.



\### Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict occurred because branch-a and branch-b independently modified the same line in conflict-demo.md. Git could not automatically determine whether the deployment target should be staging or production. I resolved the conflict by retaining staging as the initial deployment target, with production deployment taking place after approval. Teams can reduce merge conflicts by regularly synchronizing their branches, communicating planned changes and keeping changes small and focused.



\### Q3. What would be lost if people merged straight into main without a pull request?



Merging directly into main without a pull request would remove an important opportunity to review and discuss proposed changes before integration. Developers could introduce incorrect or incomplete changes without checking the acceptance criteria. It would also reduce traceability because the review discussions and documented relationship between the Issue and implementation might be missing. Therefore, pull requests help improve software quality, accountability and controlled change management.



