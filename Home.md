Welcome to the Git wiki!

You can use the below instrctions to check your current branch:
`git status`

```
git checkout master
git pull --rebase origin master
git rebase master CUB-52322
```

我们本地可以利用 `git checkout -b CUB-52322` 创建新的branch；
修改之后进行commit:
```
git add .
git commit
```
利用`git remote -v` 查看远端的 Repo 以及对应的 Branch；

利用`git checkout BranchName` 在本地切换branch，例如;  
`git checkout master`  
`git checkout CUB-52322`

利用`git push`来提交代码到远端，例如：  
`git push private CUB-52322`

We should figure out some key points:  
When we commit out modification into local branch, the log will generate one commitID, and when we push our code into remote branch, the commitID will continuously use 