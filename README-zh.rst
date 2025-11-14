Renode 文档
========

此仓库包含 `Renode 框架（Renode Framework） <https://www.renode.io>`_ 的文档，它是由 Antmicro 提供的面向多节点嵌入式网络的虚拟化开发工具。

文档托管在 `Read the Docs <https://renode.readthedocs.org>`_。

构建流程
----

生成 HTML 文档请运行::

    make html

生成 PDF 文件请运行::

   make latexpdf

Linux 系统需求
----------

* Sphinx 1.5
* myst-parser、sphinx_tabs、sphinxcontrib-svg2pdfconverter 模块
* texlive-full（用于 PDF 版本）
