With team growing-up its urgent to establish a workflow to keep consistency and productivity. 

The present workflow is based on GitFlow, where the use of dedicated branches for different environments (production and development) and support branches (topic-branch, hot-fix, next) allows the parallel development of new features and bugs/issues fixes without interfering with production environment. 

## Git Structure
### Master branch
* branch: master 
* deploy: seli.uazuay.edu
* environment: production

In this branch we keep the code version of production.
The master branch stores the official release history
It's also convenient to tag all commits in the master branch with a version number.

### Develop branch
* branch: dev
* deploy: dev.seli.uazuay.edu
* environment: development

In this branch we keep all new features that are fully implemented.
This branch is branched off master branch.

```git
git branch develop
git push -u origin develop
```

### Feature branches
> feature/10

* branch: [topic-branch] 
  * name convention: feature/[feature index] 
* deploy: topic.seli.uazuay.edu.ec
* merge: dev

A temporary branch for each feature's development cycle.
This branch is branched off from develop branch.

```
git checkout develop
git checkout -b feature/10
```

When the feature is complete (implemented and tested), this branch is merged back to dev branch.

```
git checkout develop
git merge feature/10 --no-ff
git branch -D feature/10
```

### Release branch
 
* branch: [release-branch] 
  * name convention: next/[version]
* deploy: next.seli.uazuay.edu.ec

In this branch we keep the features for the next release.
On this branch no new features can be added. Only bug fixes, documentation generation, and other release-oriented tasks should go in this branch.
This branch is branched off from develop branch.

```
git checkout develop
git checkout -b next/2.0.0
```

Once it's ready to ship, the release branch gets merged into master and tagged with a version number. In addition, it should be merged back into develop, which may have progressed since the release was initiated.

```
git checkout master 
git merge --no-ff next/2.0.0
git tag -a 2.0
git checkout dev 
git merge --no-ff next/2.0.0
git branch -D  next/2.0.0
```

### Hot-fix branch
* branch: [hotfix-branch] 
  * name convention: hotfix/[version]
* deploy: fix.seli.uazuay.edu.ec

A temporary branch for bug fixes. 
This branch is branched off from master branch.

```
git checkout master
git checkout -b hotfix/1.2.0
```
This branch is merged back on master and develop (or the current release branch), and master should be tagged with an updated version number.

```
git checkout master
git merge hotfix/1.2.0
git tag -a 1.2
git checkout dev (or next if exists one)
git merge hotfix/1.2.0
git branch -D hotfix/1.2.0
```

## Development Cycle and Gitflow


![fluxogram of master-branch workflow](https://docs.google.com/drawings/d/e/2PACX-1vRwExR7AMHwZXDN3DHJVi_OA6OBwyZElpQGayvZNjJ0fGfXQ-kP0mwjvgjNOYD0yiDi_i9bsFvM0lKg/pub?w=584&h=1033)

![Fluxogram of dev and next branches workflow](https://docs.google.com/drawings/d/e/2PACX-1vSLwq8r1UfY9iK2gYnVnZq6qA53a4frXZ2evZbeALeLCaWAEemEEF1f7shzfogtTjUl3nVZ4HWQQfFY/pub?w=1085&h=892)

![Fluxogram of development cycle workflow](https://docs.google.com/drawings/d/e/2PACX-1vTh7Zi-h6OiExDcdgeXKJN2oJTmjlDZb9khahPGTckFREdEDr0p8hTXOsiiTGz6YCnHH518Y37n5M7A/pub?w=959&h=972)



