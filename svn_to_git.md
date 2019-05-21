# 简单介绍利用官方git svn插件迁移svn仓库
## 简介
git svn是一个把代码从svn仓库迁移到git仓库的工具，官方的使用文档参考[Git - 迁移到Git](https://git-scm.com/book/zh/v1/Git-%E4%B8%8E%E5%85%B6%E4%BB%96%E7%B3%BB%E7%BB%9F-%E8%BF%81%E7%A7%BB%E5%88%B0-Git)，本文中对几个具体的步骤进行提炼。

## svn迁移到git步骤
**1.构建user.txt**

user.txt是一个把svn用户和git用户关联起来的文档，如果svn用户少的话，可以直接手填，例如：`svn_user = git_user <git_user@git.com>`。官方推荐获取svn用户名文档命令为`svn log ^/ --xml | grep -P "^<author" | sort -u | perl -pe 's/<author>(.*?)<\/author>/$1 = /' > users.txt`。执行完命令后会在本地生成user.txt，svn列的用户名已经自动生成，git的用户名还是需要手动填写。

**2.用git svn导入svn库**

导入svn库命令为`git svn clone http://my-project.googlecode.com/svn/ --authors-file=users.txt --no-metadata -s git_project_dir`，如果提示命令不存在，则需要执行`yum install git-svn`安装一下对应的插件。命令执行完之后，会把svn的主干和分支的代码和提交记录都检出到本地。

如果svn库不是标准的trunk/branches/tag目录结构，则需要手动指定对应的trunk/branches/tag，命令例如`git svn clone http://my-project.googlecode.com/svn/ --authors-file=users.txt --no-metadata --branches /your_branches --trunk /your_trunk --tag /your_tag git_project_dir`。执行完命令之后，会把指定的主干和分支代码检出下来。

**3.构建新的分支**
把svn的分支变成真正的git分支，命令`git for-each-ref refs/remotes/tags | cut -d / -f 4- | grep -v @ | while read tagname; do git tag "$tagname" "tags/$tagname"; git branch -r -d "tags/$tagname"; done`。

**4.提交到远程git仓库**
首先把本地仓库和远程仓库关联起来，命令为`git remote add origin git@my-git-server:myrepository.git`。

然后提交主干分支，命令为`git push origin --all`。

提交tag，命令为`git push origin --tags`。

到此，svn仓库迁移到git仓库完成。如果svn仓库比较大的话，那在第二步检出svn仓库到本地的操作可能耗时会比较久，耐心等待即可。