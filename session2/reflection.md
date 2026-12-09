# Reflection

## Q1: How do Issues and pull requests together support change control?

Issues help a team record and describe a problem or proposed change before any development work begins. Pull requests allow team members to review the changes, provide feedback, and discuss improvements before merging them into the main branch. Linking a pull request to an Issue also creates a clear connection between the reason for the change and the actual implementation. This process makes changes easier to track and manage.

## Q2: Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?

The conflict in Part 4 happened because branch-a and branch-b modified the same line in the same file with different values. Git could not automatically decide which change should be kept, so manual conflict resolution was required. A team could reduce such conflicts by communicating regularly, dividing file responsibilities, and pulling the latest changes before starting new work. Frequent integration and smaller commits can also help prevent conflicts.

## Q3: What would be lost if people merged straight into main without a pull request?

Merging directly into main without a pull request would reduce opportunities for other team members to review and discuss changes. Mistakes or problems might go unnoticed because there would be no formal review process before merging. The team would also lose useful feedback and a clear record of the decisions made during the review. This could make collaboration and change tracking more difficult.
