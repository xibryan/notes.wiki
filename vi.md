# 配置
Vim 的全局配置一般在/etc/vim/vimrc或者/etc/vimrc，对所有用户生效。用户个人的配置在~/.vimrc。

1. 显示行号：`:set number`， 关闭行号：`:set nonumber`，查询配置项(配置项后面加上问号)：`:set number?`
2. 自动换行：`:set wrap`，不自动换行：`:set nowrap`
3. 高亮搜索匹配结果：`:set hlsearch`
4. 打开语法高亮：`:syntax on`
5. 设置编码：`:set encoding=utf-8`
6. 高亮光标所在行：`:set cursorline`

参考：https://www.ruanyifeng.com/blog/2018/09/vimrc.html