# Naming

### General
* Avoid abbreviations - they are harder to decipher
* use consistent names for all symbols
* Names of folders and files should clearly convey their intent. For example, `app/notes/note-list.component.ts` may contain a component that manages a list of notes
* Only use single quotes in js/ts files
* Use double quotes in .html templates

### Method Names
#### API Requests should use `fetch`
examples:
* `fetch<resource>By<filter>`

#### Front End requests should use `get`
examples:
* `get<resource>HumanName`
* `get<resource>WeeklyScheduleString`


### File and directory names
* use all lowercase
* use dashes to separate words in the descriptive name
* use dots to separate the descriptive name from the type
* follow a pattern that describes the file's feature then its type. The recommended pattern is `feature.type.ts`

### Symbol names
* use camel case for symbols
* use upper camel case for class names
* suffix all exported symbols with their type except for models
* Only use nv- prefix for components or component/directive properties with single-word names
  * this is to avoid conflicting with current or future native elements/properties
  * E.g. nv-title makes sense to avoid conflict with native HTML title property

### File names and symbols
* match the name of the symbol to the name of the file
* give the filename the conventional suffix (such as .component.ts, .directive.ts, .module.ts or .service.ts) for a file of that type (except for models, see below)
* a file that exports a factory should use the .service.ts type
* a model filename should NOT have a type suffix
* if a component has an nv- prefix, the prefix should exist in both the symbol and the file

# Generic Conventions
#### Store conditions using let/const
DO THIS:
```
const isSenior = cohort.studentYear >= 4;
if (isSenior) {
 // do stuff
}
```

NOT THIS:
```
if (cohort.studentYear >= 4) {
 // do stuff
}
```

#### Function calls should not be a parameter in another function call.
DO THIS:
```
const students = this.SDCStore.getFlattenedStudents()
doStuff(students, 1);
```
NOT THIS:
```
doStuff(this.SDCStore.getFlattenedStudents() , 1)
```
#### Destructing Pattern
DO THIS
```

```
NOT THIS
```
```

#### Promise Pattern - Use Await/Async
* Don’t nest promises -> chain `.then` and have one `.catch` at the end of the chain.

#### Using setUi

# Hot Fix Process

### MAKE HOTFIX TO PROD

1. Make sure Hot Fix has a Pivotal Card (card should have the “hot fix” label)
2. `git checkout origin/prod -b TOPIC-hotFix-prod`
4. Make fix 
5. Run unit tests
6. Run linting
7. Make commit (only one commit, squash if necessary to make it one commit)
8. `git push origin <TOPIC-hotFix-prod>`
9. Open PR on GitHub (base branch should be `prod`)
10. Check diffs to make sure only hotFix is being merged to `prod`
11. Wait for CircleCI to pass
12. Immediate code review
13. Merge to `prod`
14. Pivotal Card should be set to “Delivered” and add a comment to notify QA team that card has been delivered

### CHERRY-PICK HOTFIX TO MASTER
1. `git checkout origin/master -b TOPIC-hotFix-master`
3. `git cherry-pick #commitHash`
8. `git push origin <TOPIC-hotFix-master>`
5. Create PR (base `master`)
6. Check diffs to make sure only hot fix is being merged to `master`
7. Wait for CircleCI to pass
8. Merge to `master`

### MERGE MASTER TO STAGING
1. `git checkout master`
2. `git pull master`
3. `git branch -D staging`
4. `git checkout origin/staging -b staging`
5. `git merge master`
6. `git push`

# PR Naming Conventions

### Title
* [#CardNumber]  Title

### Labels
* Use “hotFix” label for Hot Fixes
* “WIP” label for PRs that are a work in progress
* “DO NOT MERGE” - PRs that are reviewed and ready to be merged but are awaiting green light from QA/Danielle
* “BACKEND DEPENDENCY” - has a backend PR dependency
* “PAIR PROGRAMMED” - collaborative PR
* Prefix temporary labels with “TEMP”

# Lodash vs JS Native Methods 
* Judgement call
* However, if there is a strong preference for some particular methods, this will be documented in the Wiki
* Keep in mind that some methods in lodash can work with objects (where this is not the case in the Native JS, e.g. “forEach”)

# Usage of JS Date Obj vs moment
* Check for cross-browser compatability
* Use “DateHelpers” class to house any logic related to Dates moving forward
* Use “moment”, unless concerned with performance 
    * Date can be much faster

# Adding Comments to Code
* Any time you write a comment, add initials

### Visual
* for features/fixes with a visual component take screenshot or video and post on new #visualchanges slack channel
    * As soon as a fix/feature with a visual component has been completed, take a screenshot and post it in the #visualchanges slack channel
    * Tag Chris
    * Also tag Danielle if she requested change

# Component Modules
### When should components have their own module?
* Every entity has its own module
* Exceptions should be made using judgement

# Copying Objects
* Deep copy -> use `_.cloneDeep`
* Shallow copy -> use `Object.assign`

# Frontend Test Coverage Baselines
* Set baselines to what they are now, if not, make karma fail.
* Aim for 100% on new files, but at least have 75% test coverage.
* One legacy file per person, per sprint, until we get all files to at least 75% coverage.
* Exclude HotFixes from 75% coverage for file, but do add tests for the HotFix.

Rollbar Logging
* Err
    * could lead to app breaking 
    * misleading data 
    * QA team prioritizes
* Warning
    * Non-breaking
    * Something unlikely to happen, edge case guard.
    * QA team prioritizes
* Debug 
    * Non-breaking
    * Dev is actively looking for more context.
    * Devs are responsible for cleaning up Rollbar