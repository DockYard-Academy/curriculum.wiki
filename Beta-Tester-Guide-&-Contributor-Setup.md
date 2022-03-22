Follow this guide to get the curriculum up and running on your machine.
Unfortunately, configuration and setup can often be different on everyone’s computer.
We’ve done our best to include the necessary steps to get the curriculum up and running,
But if you encounter a problem getting started, please raise an issue.

## Set Up A Code Editor
It's recommended that you install Visual Studio Code as your primary code editor for this course.
https://code.visualstudio.com/

## Fork the Repo
To create pull requests and submit changes to the curriculum, you will need your 
fork of the project. A fork is a version of the project that you manage.

Fork the repo by clicking the **Fork** button in the top right corner on Github.

![image](https://user-images.githubusercontent.com/14877564/159566565-1d438bc2-3022-411b-8d9a-2c99f2742db1.png)

## Install Github Desktop

While GitHub desktop is not required, it is the most straightforward git solution for a new user.

Install Github Desktop here: https://desktop.github.com/.

Use GitHub Desktop to clone your fork of the beta_curriculum repo.

![image](https://user-images.githubusercontent.com/14877564/159566725-e65aed6b-c3ee-430b-9a4c-4649b586e01e.png)

![image](https://user-images.githubusercontent.com/14877564/159566869-7dc6c0c3-972f-4908-a28c-08ea0bff8cfe.png)


## Command Line
You will need to use the command line to install `livebook` and `elixir` to run the curriculum on your computer.

The command line differs depending on your operating system.

- **Windows**: Search for Use the Command Prompt or the Powershell program. Generally, run in administrator mode to avoid permission issues. If you don't have a specific preference, then use Powershell.
- **Mac or Linux**: Use the Terminal app.

## Install Elixir
- **Windows**: Download and install https://github.com/elixir-lang/elixir-windows-setup/releases/download/v2.2/elixir-websetup.exe
- **Mac**: Enter `brew install elixir` in the Terminal.
- **Ubuntu**: Enter the following in the Terminal: 
  - `wget https://packages.erlang-solutions.com/erlang-solutions_2.0_all.deb && sudo dpkg -i erlang-solutions_2.0_all.deb`
  - `sudo apt-get update`
  - `sudo apt-get install esl-erlang`
  - `sudo apt-get install elixir`

Enter `elixir -v` in your command line to ensure your Elixir version is correct.
 It should be `1.13.3` or higher.
```
Erlang/OTP 24 [erts-12.3] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Elixir 1.13.3 (compiled with Erlang/OTP 24)
```

## Install Livebook
In the command line, enter:

```
mix escript.install github livebook-dev/livebook
```

Run the following to ensure your livebook version is correct.
```
livebook -v
```

It should match the latest livebook version.
```
Erlang/OTP 24 [erts-12.3] [source] [64-bit] [smp:8:8] [ds:8:8:10] [async-threads:1] [jit]

Elixir 1.13.3 (compiled with Erlang/OTP 24)

Livebook 0.5.2
```

## Create A Solutions Branch
It's wise to create a solutions branch to complete the reading and exercises.
That way, if you want to submit a pull request to the curriculum, your main branch doesn't have any completed exercises or other changes.
You generally don't want to do any work on the `main` branch of your fork.

Go to the project folder in your terminal and run:
```
git checkout -b solutions
```

Now you can work on solutions and exercises.
## Run the Project

Run the following in the project folder in your command line.

```
livebook server start.livemd
```

You should see the Course Outline page where you can find the reading materials and exercises for the course.

![image](https://user-images.githubusercontent.com/14877564/159567236-bcce7c46-ffe3-4e21-8c56-0a2a046edeb0.png)

As you complete reading material and exercises, you should commit and push your changes to the solutions branch.

```
git add .
git commit -m "finished boolean reading material"
git push
```

## Pull Updates
The course updates very frequently. You can `fetch upstream` to pull changes from the main DockYard-Academy Github into your fork.

![image](https://user-images.githubusercontent.com/14877564/159561096-055196f0-6639-4777-885d-5d0ada3a18df.png)

Select the **Fetch and Merge** option.

![image](https://user-images.githubusercontent.com/14877564/159561260-750b3b50-751a-4e82-805c-f0d3a1ecc367.png)

You should notice that your fork is up to date with the main branch of DockYard-Academy.

![image](https://user-images.githubusercontent.com/14877564/159561299-7a774bff-8058-4483-a7b9-fd19fe28641e.png)

Now you need to get these changes onto your local version. Go to the project folder in the command line.
Ensure you are on the `main` branch by running: 

```
git checkout main
```

Then pull the latest changes onto your local main branch.

```
git pull main
```

Then checkout into your solutions branch.

```
git checkout solutions
```

And merge the latest changes from `main` into your solutions branch.

```
git merge main
```

You may need to resolve any merge conflicts if they exist.

## Creating A Pull Request

To create a pull request, ensure your fork on github is up to date with DockYard-Academy.
Then in your command line, ensure you are on the main branch and are up to date with the latest changes.

```
git checkout main
git pull
```

Create a new branch for your PR. Usually, it's common to name the branch after the changes you are going to make, or after the issue number that they
are addressing. However, there is no strict format for branch names.

```
git checkout -b issue-6
```

Then write your feature, committing changes as you work.

```
git add .
git commit -m "fixed typo in arithmetic section"
```

When you are ready push the changes.

```
git push
```

You may need to set upstream if you have not already.

```
git push --set-upstream origin issue-6
```

Go to your fork on GitHub. You should see an option to **Compare & pull request**.

![image](https://user-images.githubusercontent.com/14877564/159568754-760385af-a137-4b33-8576-c296c7f7d0a0.png)

Write your description and click **Create pull request**

![image](https://user-images.githubusercontent.com/14877564/159569341-32a59146-a871-4f2c-980a-b6a4c087ada1.png)

## Writing Contribution Guide
If you are editing or creating course content, please follow this style guide:
- Code keywords such as `defimpl`, `defprotocol`, and `end` should use backticks (``).
- Important or new concepts should be in **bold** the first time you introduce them.
- Use title case without a period in headers.
- Code should be in an executable elixir cell unless it is pseudocode or it reduces the clarity of the lesson.
- Text should be run through [grammarly](https://app.grammarly.com/) to ensure correctness. The free features should be sufficient.
- Lessons should have a **Setup** section for any necessary dependencies.
- Each new major concept should be in its own section. Each section should strive to provide at least one student interaction portion, typically using the **Your Turn** heading.