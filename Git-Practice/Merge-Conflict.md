# Git Merge Conflict

## What is a Merge Conflict?

A merge conflict occurs when Git cannot automatically combine changes from two different branches.

It usually happens when two branches modify the same lines of a file.

## Causes of Merge Conflicts

1. Two developers edit the same line.
2. Different changes are made to the same section.
3. Changes are merged from different branches.

## How to Resolve a Merge Conflict

1. Identify the conflicting file.
2. Open the file and inspect the conflict markers.
3. Decide which changes should be kept.
4. Remove the conflict markers.
5. Save the corrected file.
6. Stage the resolved file using git add.
7. Complete the merge commit if required.

## Git Conflict Markers

- <<<<<<< HEAD
- =======
- >>>>>>> branch-name

## Useful Commands

git status

git merge branch-name

git add filename

git commit

## Conclusion

Understanding merge conflicts helps developers collaborate effectively and maintain consistent project files.
