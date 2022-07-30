Speak with your instructor if you would like support. Unsafe usage of Git can lead to loss of progress on the curriculum.

## Clean Git Status

Before starting a lesson or exercise, ensure you have no active changes and are on the `main` branch by running the following in the command line from the curriculum folder.

```sh
$ get status
On branch main
nothing to commit, working tree clean
```

**Reviewing, Committing, or Discarding active changes**.

If you have active changes, you may find the [Source Control](https://code.visualstudio.com/docs/editor/versioncontrol) feature in Visual Studio Code convenient for selectively committing or discarding changes.

**Switching to the main branch**.

If you are not on the `main` branch, you can switch to it by running the following from the command line in the curriculum folder.

```sh
git checkout main
```

## Create a new branch

Once ready to start a lesson or exercise, create a new branch to track your progress.
The name of the branch should reflect the name of the lesson or exercise. For example the `"Boolean Operators"` exercise could be on the `boolean-operators` branch.

```sh
git checkout -b boolean-operators
```

## Complete the exercise/lesson.

As you complete the exercise or lesson, **Unstaged Changes** will be tracked in git automatically.

## Stage Changes.

Once finished the exercise or lesson, stage your changes using the [Source Control](https://code.visualstudio.com/docs/editor/versioncontrol) feature in Visual Studio Code or by running the following from the command line in the curriculum folder.

```sh
git add .
```

## Commit Changes.

Once you have staged your changes, commit your changes using the [Source Control](https://code.visualstudio.com/docs/editor/versioncontrol) feature in Visual Studio Code or by running the following from the command line in the curriculum folder.

Use a meaningful commit message to describe your changes. For example, the message for the Boolean Operators exercise could be `"complete boolean operators"`.

```sh
git commit -m "complete boolean operators"
```

## Push Changes

Once commited, push your changes to the remote curriculum repository by running the following command where `boolean-operators` is the name of the current branch.

```sh
git push -u origin boolean-operators
```

## Create a Pull Request.

Once your changes have been pushed, [create a pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) to merge changes into your `main` branch.

## Merge Pull Request.

Review your changes in the **Files Changed** section of your pull request and ensure you are happy with your submission. Then [merge the pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/merging-a-pull-request).

## Pull Changes

The `main` branch of your remote repository should be updated. However, your local repository is not. Switch to the `main` branch by running the following in the command line from your curriculum folder.

```sh
git checkout main
```

Then pull the changes by running the following in the command line from your curriculum folder.

```sh
git pull
```

## Troubleshooting

If you encounter any issues, speak with your instructor. Unsafe Git usage can lead to loss of progress on the course.