# GIT Commands

## Initiate a project

```git
git init
```

## Set User name and email

```git
git config --global user.name "MY NAME"
git config --global user.email "MY-EMAIL"
```

## Check all configurations

```git
git config list
```

## Add file to stage

```git
git add filePath/fileName
```

## Restore a file to original state

```git
git restore filePath/fileName
```

## Add all files to stage

```git
git add .
```

## Restore all files to original state

```git
git restore .
```

## Create a commit with finished task

```git
git commit -m "my message - single line message - only header"
// or
git commit -m "my message header

optional message body line 1
optional message body line 2
optional message body line 3
optional message body line ...

optional message footer
"
```

## Link local repo to GitHub repo

```git
git remote add origin <<MY_REPO_URL>>
```

## Check current remote repo

```git
git remote -v
```

## Push updates to GitHub repo

```git
// First time only
git push -u origin main

// After that
git push
```

## THE ORDER OF ONLINE UPDATES

```git
git add .
git commit -m "MY MESSAGE"
git push
```
