# Sphinx 版本注意事项

Sphinx 对 Markdown 的支持并不理想，推荐大家直接写 RST，同样是标记语言，如果不习惯请先写好 Markdown 然后利用 Pandoc 转换。

```shell
pandoc --from markdown --to rst -s xxx.md -o xxx.rst
```

转换后的文档仍然需要微调，否则编译时会出现各种各样的奇怪问题。

## 编辑器推荐

- Sublime + sumlime-rst-completion 插件
- VSCode + reStructuredText 插件

## 公式支持

文档编译时加载了 MathJax 插件，当你用 Pandoc 转换后会在文件头生成 `role` 之类的声明，该声明是用于 Latex 的，需要去掉。

行内公式

```reStructuredText
:math: `a = b + 1`
```

行间公式

```reStructuredText
.. math::
   
   a = b + 1
```

## 本地编译

文档中已经包含了 Makefile，Linux 下未测试。

```shell
pip install -r requirements.txt
make html
```

编译后的文件会生成在 `_build/html` 文件夹下。

## 其他

- 各级标题的下标线需要多于标题长度
- 在markdown中， '\x00' 需要写为 `\x00`，否则pandoc生成时会出现问题。