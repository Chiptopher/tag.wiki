Welcome to the tag wiki!

## Commands
### Initialize
```
tag init <PATH>
```
Initialize the root folder for tag tracking. Similar to `git init`, the provided PATH will become the base for all tagged files for that directory, and the directories beneath it.

### Add Tag
```
tag file <FILE NAME> <TAG NAME>
```
Add a given tag from a file. FILE NAME must be a path to a file that actually exists. The following example will add the tag "Tag" to the file "A.txt".
```
tag file A.txt Tag
```

### Remove Tag
```
tag remove <FILE NAME> <TAG NAME>
```
Remove a tag from a file. The following example would remove the tag "Tag" from the file "A.txt".
```
tag remove A.txt Tag
```

### List All Tag for a File
```
tag list <FILE NAME>
```
Lists all the tags associated with a file. The following example would show the tags on the file "A.txt".
```
tag list A.txt
```

### List All Files with a Tag
```
tag files <TAG NAME>
```
Lists all files that have a certain tag. The following example would show the fils with the tag "Tag".
```
tag files Tag
```
