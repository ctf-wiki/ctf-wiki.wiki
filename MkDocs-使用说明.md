[MkDocs](http://www.mkdocs.org/) 是一个快速、简单、优雅的静态网站生成工具，适用于项目文档编写。文档内容采用 Markdown 格式，配置文件为一个独立的 YAML 文件。

## 安装

MkDocs 支持 Python 2.7, 3.3, 3.4, 3.5 与 pypy。

通过 pip 安装 MkDocs。

```shell
pip install mkdocs
```

通过运行 `mkdocs --version` 命令检查是否安装成功。

```shell
mkdocs --version
mkdocs, version 0.17.2
```

## 目录配置

在 `mkdocs.yml` 中配置目录。

```yml
pages:
- Home: 'index.md'
- About: 'about.md'
```

多级目录可如下配置。

```yml
pages:
- Home: 'index.md'
- User Guide:
    - 'Writing your docs': 'user-guide/writing-your-docs.md'
    - 'Styling your docs': 'user-guide/styling-your-docs.md'
- About:
    - 'License': 'about/license.md'
    - 'Release Notes': 'about/release-notes.md'
```
