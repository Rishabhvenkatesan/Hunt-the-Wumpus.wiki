# Using Git in Eclipse

The basic git workflow in Eclipse is pretty straightforward after all. After making changes to your files in the Eclipse editor or Windows File Explorer. Simply right click on the repository in the 'Git Repositories' tab. 'Commit...' will allow us to stage changes to the changelist, commit our changes, and push to the remote repository.

![Commit](https://user-images.githubusercontent.com/6408603/76057761-468d7a00-5f2f-11ea-8beb-12498152a378.png)

<br/>
Clicking he 'Commit...' button will pop open a 'Git Staging' tab. This view shows us the current changed files.
<br/>

![Unstage](https://user-images.githubusercontent.com/6408603/76057769-4db48800-5f2f-11ea-8c54-892788470706.png)

<br/>
'Unstaged changes' are files that have been added, deleted, or modified but we haven't specified for being included in our next commit. They won't be pushed to the repository unless we stage them using the button in the top-right of the text box.
<br/>

![StageButton](https://user-images.githubusercontent.com/6408603/76057773-51480f00-5f2f-11ea-8b88-11d012e8b373.png)

<br/>
'Staged changes' are changes which we plan to include in our next commit and push to the remote repository. Once we supply a message noting the changes that were made
<br/>

![Stage](https://user-images.githubusercontent.com/6408603/76057777-53aa6900-5f2f-11ea-8abd-bd64ab5b99c1.png)

<br/>
To get new commits from the remote repository just use the 'Pull' option. This is found by right-clicking on the repository in the 'Git Repositories' tab and clicking 'Pull'. Make sure you revert or commit[^1] your changes, otherwise the operation will fail telling you to do so.
<br/>

![Pull](https://user-images.githubusercontent.com/6408603/76059684-61162200-5f34-11ea-8ec9-f77694b40957.png)

[^1] You may also *stash* your changes, which isn't difficult but isn't part of basic workflow. It's easiest just to revert or commit changes.