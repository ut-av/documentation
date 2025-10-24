# GitHub Team Tutorial

In this short tutorial you will work with your partner to create a shared GitHub project and making your first commits. This exercise is designed to get you comfortable with the basic Git workflow and collaborating on a shared repository.

## Learning Objectives
- Understand basic Git commands and workflows

## Deliverables
- A shared GitHub repository with contributions from both students

## Prerequisites
- Have [Git](../tools/git.md) installed (git --version should work in the terminal).
- Both have [GitHub](https://github.com) accounts and are logged in.
- Both have Git configured locally:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```



## Tutorial Steps

### 1. _Student A_ creates the repository
- Go to [https://github.com](https://github.com) and click New repository.
- Name it something like git-practice.
- Check Add a README file.
- Click Create repository.

Now _Student A_ has a GitHub repo!

### 2. _Student A_ clones the repo to their computer

In a terminal:

```
git clone https://github.com/<your-username>/git-practice.git
cd git-practice
```


### 3. _Student A_ makes their first change and pushes it

	1.	Create a new file, for example:

```
echo "Hello from Student A" > hello.txt
```

	2.	Check what’s new:

```
git status
```

	3.	Stage and commit the file:

```
git add hello.txt
git commit -m "Add hello.txt from Student A"
```


	4.	Push to GitHub:

```
git push
```

Now, ensure the file is visible on the GitHub website: [https://github.com/<your-username>/git-practice](https://github.com/<your-username>/git-practice).


### 4. _Student B_ joins the project

	1.	Student A should go to the repo on GitHub, open: Settings, Collaborators, Add collaborator, enter Student B’s GitHub username and invite them.
	2.	Student B accepts the invitation (check email or notifications).


### 5. _Student B_ clones the repo and pulls the latest changes

```
git clone https://github.com/<studentA-username>/git-practice.git
cd git-practice
```

Now _Student B_ has the same files locally.


### 6. _Student B_ makes a new change and pushes it
	1.	Add another file:

```
echo "Hello from Student B" > hello_b.txt
```

	2.	Stage and commit:

```
git add hello_b.txt
git commit -m "Add hello_b.txt from Student B"
```


	3.	Push the change:

```
git push
```



### 7. _Student A_ pulls the new changes

Back on _Student A’s_ computer:

```
git pull
```

_Student A_ will now see both hello.txt and hello_b.txt locally.

## Congratulations!

You just:

- Created a GitHub repo
- Made commits
- Pushed and pulled between collaborators

This is the foundation of real-world teamwork in software development.
