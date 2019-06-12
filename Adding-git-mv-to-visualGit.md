### What is `git mv <source> <destination>`?

Git move is a command that allows for moving and renaming files and directories.

### Supported in NodeGit?

Unfortunately, it is not.

### How is it different than bash `mv`, can it be done?

It is different than bash `mv` because it actually adds the changed files/directories to staging
It can be done using Node's filesystem library (fs) function `rename()`.
The hardest part will be replicating the error cases.

### Will this be able to be completed in the next sprint?

Yes

### Prototype: 
![](https://user-images.githubusercontent.com/19715502/59371572-40e56980-8cfa-11e9-8dda-a4fbf8ffbf43.png)
