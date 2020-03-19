The board kanban
TO-DO | CODING | CODED | FUNCTIONALITY TEST | READY TO PR | REVIEW IN PROGRESS | REVIEW APPROVED | PR MERGED | DONE | FAILED
-----|------|-----|-----|-----|-----|-----|-----|-----|-----|
-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|

Bugs, Issues and Features will vbe called "item".

# TO-DO
Work that has not been started

# IN PROGRESS
Work that is actively being looked at by the team 

Developer should select one item from TO-DO list and move to CODING list to start work on it. When developer finished to code, should move the item to CODED list.

# CODE REVIEW
Work that is completed, but awaiting review.

1. Functionality test
A tester should select one item from CODED list and move to FUNCTIONALITY TEST list to start work on it. 
Once the test is finished:
  * If the solution fixes the bugs/issues or meets the feature specification, move the card to READ TO PR list.
  * if **does not**, move the card to CODING list and add label  ![#d16d51](https://placehold.it/15/d16d51/000000?text=+) [review-Failed Functionality](https://github.com/ecureuill/SELIProject/labels/review-Failed$20Functionality)
.

2. Pull Request
When the item pass in functionality test, the developer should open a Pull Request and ask for a revision. 

It's important to reference the item in the pull request, using the "Linked Issues" feature and also references the Development Cycle board. That's way, some process in the board are automated
- New PR is automatically added to PR - OPENED list waiting for the reviewers
- While PR is being revised, but doesn't receive the minimum quantity of approvals, it's moved to PR - REVIEW IN PROGRESS
- If PR receive a "Request changes", it's moved to PR - REVIEW IN PROGRESS   
If PR receive the minimum approval necessary to be accepted, it's moved to PR - REVIEWER APPROVED list

When reviewer request a change in order to approval the PR, developer should move the item to CODING list in order to start coding the changes. When finishes to code, need to pass again through functionality test.

# DONE
Work that is completely finished and meets the team's definition of done.

After the PR is approved, it should be merged and the item will be close automatically.
The item will be moved to DONE list and the PR to PR - MERGED

## BUGS AND ISSUES RESOLUTION
When a bug or issue is closed, it must be labelled with a resolution-specific label

- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) [resolution-Fixed](https://github.com/ecureuill/SELIProject/labels/resolution-Fixed)
- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) [resolution-Not Reproducible](https://github.com/ecureuill/SELIProject/labels/resolution-Not%20Reproducible)