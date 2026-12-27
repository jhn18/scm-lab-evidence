Q1. How do Issues and pull requests together support change control?



Issues document the reason for a requested change and its acceptance criteria. Pull requests contain the proposed changes and allow them to be reviewed before merging. Linking a pull request to an Issue provides traceability between the original request and the implemented solution. This helps ensure changes are properly documented and controlled.



Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The merge conflict occurred because branch A and branch B modified the same line of the same file differently. Git could not automatically decide whether staging or production was the correct deployment target. Teams can reduce conflicts by communicating their work, regularly pulling the latest changes and avoiding unnecessary overlapping modifications.



Q3. What would be lost if people merged straight into main without a pull request?



Merging directly into main would remove the opportunity to review proposed changes before integration. Incorrect or incomplete changes could enter the main branch without being detected. The team would also lose useful review discussions and feedback that help document the change process.



