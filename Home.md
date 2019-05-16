# Welcome to the vimconfig wiki! 像白痴一样从0配置vim
<br/>

## 将`.vimrc`文件备份到github
* `echo $HOME`里的`vimrc`：`~/.vimrc`才是自己的vimrc，修改做在这个文件上
* 不好在HOME下`git init`，但是为了同步可以在HOME下创建快件方式link到实际的repo里的`.vimrc`
```bash
mkdir ~/repo_folder
mv ~/.vimrc !$ #!$: 上一个命令的最后一个参数
ln -s !$/.vimrc ~ #创建link
ls -l ~/.vimrc #可以看到他是 ~/vimconfig/.vimrc 的 symlink
```
这个时候`vi ~/.vimrc` 也还能编辑因为打开快捷方式其实打开的是原本的文件，但是如果把`~/vimconfig/.vimrc`删了，快捷方式就跪了，和windows里的快捷方式一个道理。

然后在github创建同样的repo folder并且在本地`git init`就可以惹。






