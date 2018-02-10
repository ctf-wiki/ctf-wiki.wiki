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

## 文档生成与实时预览

MkDocs 提供静态文件生成和实时预览的功能。

通过 `mkdocs build` 生成静态文件，默认存放在 `site/` 文件夹下。

通过 `mkdocs serve` 进行实时预览。

```shell
$ mkdocs serve
INFO    -  Building documentation...
INFO    -  Cleaning site directory
[I 160402 15:50:43 server:271] Serving on http://127.0.0.1:8000
[I 160402 15:50:43 handlers:58] Start watching changes
[I 160402 15:50:43 handlers:60] Start detecting changes
```