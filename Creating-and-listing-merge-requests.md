# Creating merge requests
Merge requests can be created using ```gitlab merge create``` command. Available parameters:
```
  -t, --title          Required. Title of merge request.

  -s, --source         Required. Source branch.

  -d, --destination    Required. Destination branch.

  -a, --assignee       Assignee of issue.

  --assign-myself      Assigns issue to current user.

  -p, --project        GitLab project name.

  --help               Display this help screen.

  --version            Display version information.
```

# Listing merge requests
Merge requests can be listed using ```gitlab merge list``` command. Available parameters:
```
  -a, --assignee      Assignee of issue.

  --assigned-to-me    Assigns issue to current user.

  -p, --project       GitLab project name.

  --help              Display this help screen.

  --version           Display version information.

  State (positional argument 0)      (Default: opened) Merge request state. Can be opened|merged|closed|all.
```
