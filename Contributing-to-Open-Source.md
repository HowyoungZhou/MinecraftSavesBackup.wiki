> 本页面部分内容（文字、图片）翻译自[GitHub Guides](https://guides.github.com/).

# Issues
如果你发现了程序中的一个Bug（但是你不知道怎么去修复它），对文档有不解或对项目有疑问——那么创建一个话题(Issues)吧！这非常容易且不管你创建什么话题，你一般都不是唯一一个出现该问题的人，所以其他人可能会发现你的话题很有帮助。要了解更多，请查阅[Issues guide](https://guides.github.com/activities/contributing-to-open-source/index.html)（英语）。
![创建话题(Issues)入口](https://guides.github.com/features/issues/navigation-highlight.png)
[点击以创建一个新话题(Issues)](https://github.com/HowyoungZhou/MinecraftSavesBackup/issues/new)
## 提示
* 在创建话题之前检查已有的话题：话题重复对双方都无利，所以搜索整个正开放和已关闭的话题以检查你遇到的问题是否已经有人解决了。 
* 务必对自己的问题有清晰的认识：期望的结果是什么？然而却发生了什么？详细描述其他人如何重现该问题。
* 在像[JSFiddle](http://jsfiddle.net/)或[CodePen](http://codepen.io/)类似的平台上重现该问题并给出问题demo的链接。 
* 包含一些系统相关的细节，比如用的什么浏览器、库或操作系统及版本号。 
* 在你的话题或在[Gist](http://gist.github.com/)里贴出你的错误输出或日志。如果在话题里贴出来，请用三个反引号```包围起来使得能够良好的呈现给大家。

# Pull Request
如果您能够修复Bug或自己添加功能——太棒了，请发布一个Pull Request吧！确保您已经读过任何关于Contributing的文档，且需要理解License以及已经签过CLA（如果需要的话）。一旦您提交了一个Pull Request，我们就会将您的分支与已有的分支作比较来决定是否要合并（即Pull in）您作的改动。 
![Pull Request](https://guides.github.com/activities/contributing-to-open-source/convo.png)
## 参与开发并提交给我们
### Fork该项目
单击项目主页右上角的Fork按钮即可Fork该项目。
![Fork](https://github-images.s3.amazonaws.com/help/bootcamp/Bootcamp-Fork.png)
### 克隆
即使您成功的Fork了该项目，它也仅存在于GitHub上。想要为项目做出贡献，您必须把它克隆到本地。如果您安装了桌面版GitHub应用([GitHub for Mac](https://mac.github.com/),[GitHub for Windows](https://windows.github.com/))，克隆是一个轻而易举的事情。在您的Fork页面的右下角点击Clone in Desktop按钮，网页会询问您是否启动桌面版应用来克隆项目和存储项目的地址，在您的电脑上指定一个路径来保存项目源代码即可。
![Clone in Desktop](https://guides.github.com/activities/forking/clone-in-desktop.png)
### 修改并发布代码
打开您的桌面版GitHub应用，在您的Fork上右击，单击Open in Explorer,现在您便可以找到项目并对项目做出一些您预想的更改了。当您准备好提交您的更改时，在桌面版GitHub应用上输入一个提交注释然后单击提交(Commit)按钮。
![提交更改](https://github-images.s3.amazonaws.com/mac/changes/changes.jpg)
现在您已经为您的更改创建了一个快照。您可以继续作出更多更改，或创建更多快照。当您准备好将更改上传到GitHub.com时，单击同步(Sync)按钮。
### 发布一个Pull Request
最后，您将做好准备将更改并入主工程，这是开发该项目的Fork的最后一步也是最重要的一步。请您打开GitHub.com上的[项目主页](https://github.com/HowyoungZhou/MinecraftSavesBackup)，在页面顶端您会看到一个包含您最近发布的分支的提示，您可以将这个分支提交到主工程。
![最近发布的分支的提示](https://github-images.s3.amazonaws.com/help/pull_requests/recently_pushed_branch.png)
单击比较并发布Pull Request(Compare and Pull Request)按钮，您会跳转到一个讨论页，您可以输入题目和描述（可选）。提供大量有用的信息说明为什么要对您的Pull Request提起重视很重要的。我们会判断您的更改是否有意义并决定是否合并您的更改。
![发布Pull Request](https://github-images.s3.amazonaws.com/help/pull_requests/pullrequest-send.png)
输入完成后，点击创建Pull Request(Create pull request)即可发布您的Pull Request.
## 提示
* [Fork](https://guides.github.com/activities/forking/)该项目库并将它克隆到本地。通过添加为远程的方式在本地连接到原来的"Upstream"库。经常从"Upstream"库Pull in改动以保持库最新，这样当你提交Pull request时，就不大可能发生合并冲突了。点击[这里](https://help.github.com/articles/syncing-a-fork)（英语）查看更多的指导细节。
* 为你的编辑单独建立一个[分支](http://guides.github.com/overviews/flow/)。
* 务必清楚所出现的问题以及如何重现该问题或为什么你的功能有帮助。然后同样的要清楚做一些改变有哪些步骤。 
* 最好测试一下。在任何已有的测试（如果存在）上运行你所做的改动并在必要时创建新的测试。不管测试存不存在，都要确保你的改动不会破坏已有的项目。 
* 如果你的改动包含了HTML/CSS方面的不同，那么请包含改动前和改动后的截图。将你的图片拖放到你Pull Request的正文里。 
* 尽你所能的在项目的风格上多做努力。这可能意味着使用不同于你自己Github库中采用的缩进，分号或注释，但是这让我们更容易合并，也让其他人更容易理解和以后的维护。

# 开放的Pull Requests
一旦您发布了一个Pull Request，就会有一个讨论围绕你提出的改变作出探讨。其他的贡献者和用户可能会参与进来，但最终由我们做决定。你可能会被要求对你的Pull Request做一些改变，如果这样，请给你的分支添加更多的Commit并Push它们——它们将自动的加入到已有的Pull Request里。如果你的Pull Request被合并了——太好了！如果没被合并的话，也没什么大不了的，也许这不是项目我们所期望看到的改动，亦或者我们已经致力于该Bug或功能。这种情况有可能发生，所以我们的建议是：对收到的结果做出反馈，进一步努力然后再次Pull Request出去。