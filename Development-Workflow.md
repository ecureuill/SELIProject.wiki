The board kanban [DEVELOPMENT CYCLE](https://github.com/ecureuill/SELIProject/projects/2)
TO-DO | CODING | CODED | FUNCTIONALITY TEST | FUNCTIONALITY TEST  FAILED | READY TO PR | REVIEW IN PROGRESS | REVIEW APPROVED | PR MERGED | DONE
-----|------|-----|-----|-----|-----|-----|-----|-----|-----|
|||||||||

Bugs, Issues and Features will vbe called "item".

# TO-DO
Work that has not been started

# IN PROGRESS
Work that is actively being looked at by the team 

Developer should select one item from TO-DO list and move to CODING list to start work on it. When developer finished to code, should move the item to CODED list.

# CODE REVIEW
Work that is completed, but awaiting review.

## Functionality test
A tester should select one item from CODED list and move to FUNCTIONALITY TEST list to start work on it. 
Once the test is finished:
* If the solution fixes the bugs/issues or meets the feature specification, move the card to READY TO PR list.
* if **does not**, move the card to FUNCTIONALITY TEST FAILED list

### Test Failed
Developer should move the item for CODING list to work on it.

## Pull Request
When the item pass in functionality test, the developer should open a Pull Request and ask for a revision. 

It's important to reference the item in the pull request, using the "Linked Issues" feature and also references the Development Cycle board. That's way, some process in the board are automated.

- New PR is automatically added to PR - OPENED list waiting for the reviewers
- While PR is being revised, but doesn't receive the minimum quantity of approvals, it's moved to PR - REVIEW IN PROGRESS
- If PR receive a "Request changes", it's moved to PR - REVIEW IN PROGRESS   
If PR receive the minimum approval necessary to be accepted, it's moved to PR - REVIEWER APPROVED list

### Reviewer comments and requests 

Reviewers can submit feedback in form of commentaries or explicitly request changes in code to approve the PR. 
It's important that the developer watch the PR process to answer the feedback or start to work on the changes (move item back to CODING list). 

# DONE
Work that is completely finished and meets the team's definition of done.

After the PR is approved, it should be merged and the item will be close automatically.
The item will be moved to DONE list and the PR to PR - MERGED

##  Bugs and issue resolutions
When a bug or issue is closed, it must be labelled with a resolution-specific label

- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) [resolution-Fixed](https://github.com/ecureuill/SELIProject/labels/resolution-Fixed)
- ![#50d8b6](https://placehold.it/15/50d8b6/000000?text=+) [resolution-Not Reproducible](https://github.com/ecureuill/SELIProject/labels/resolution-Not%20Reproducible)