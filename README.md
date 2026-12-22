# 雪镜 Translator 查词辞典数据包

这个仓库只放数据，不放代码。[Releases](https://github.com/YuK1NO-0/xuejing-dictionaries/releases) 里的 ZIP 是雪镜 Translator「设置 › 查词 › 辞典」下载和导入用的辞典包。程序按内置清单核对每个包的字节数和 SHA-256，核对不上就不安装；别人转存的同一文件也能用「从文件导入…」装上。

This repository holds data only: lookup dictionaries for 雪镜 Translator, downloaded or imported from *Settings › Lookup › Dictionaries*. Each package is checked against the program's built-in list (size and SHA-256) before it is installed.

## 数据包

| 包 | 内容 | 许可 | 署名 |
| --- | --- | --- | --- |
| `jmdict-en.zip` | 日英：JMdict 英文版（EDRDG） | CC BY-SA 4.0，并遵守 [EDRDG 许可](https://www.edrdg.org/edrdg/licence.html) | JMdict is the property of the Electronic Dictionary Research and Development Group (EDRDG), used in conformance with the Group's licence. [项目页](https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project) |
| `ja-wiktionary.zip` | 日日：日语维基词典「日本語」，经 [kaikki.org](https://kaikki.org/jawiktionary/)（Wiktextract）提取 | CC BY-SA 4.0 | Text by [Wiktionary contributors](https://ja.wiktionary.org/), CC BY-SA 4.0. |
| `ecdict.zip` | 英汉 / 英英：[ECDICT](https://github.com/skywind3000/ECDICT)（skywind3000） | MIT；英文释义来自 Princeton WordNet，附 WordNet 3.0 许可 | ECDICT by skywind3000 (Linwei), MIT. WordNet 3.0 Copyright 2006 by Princeton University. |

每个 ZIP 的根目录有三个文件：辞典本体 `<来源>.sqlite`、`LICENSE.txt`（许可全文）、`ATTRIBUTION.txt`（署名、来源地址、做了哪些改动）。单独拿到一个 ZIP 也带着完整署名。各包的这两个文本也在本仓库 [`packages/`](packages/) 里，许可全文在 [`LICENSES/`](LICENSES/)。

日中辞典（zh-ja-dict）随程序附带，不在这里。

## 改动

只改格式：上游数据转换成 SQLite，供离线查词。JMdict 的实体代码保留为短代码；日语维基词典只保留词头、读音、写法、词性和释义，去掉例句、翻译和活用表；ECDICT 保留单词、音标、中文释义、英文释义和变形，转换时修正少数错词。每个数据库的 `meta` 表记录上游下载地址、下载时间、上游日期和原始文件的 SHA-256。

转换器是雪镜 Translator 源码里的 `Tools/LookupBuilder`（GPL v3）：`Source/Get-LookupDictionaries.ps1 -Update` 下载并转换，`LookupBuilder package` 打包并输出程序清单要填的一行。

## 更新节奏

每次雪镜发版重建一次，并且最长 3 个月重建一次（EDRDG 要求 JMdict 的使用者定期更新数据）。Release 用转换日期（UTC）命名，旧 Release 保留，供旧版程序下载。

## 许可

各数据包按上表各自的许可发布。转换后的数据库是改编作品，CC BY-SA 4.0 的包仍按 CC BY-SA 4.0 发布；不对数据主张任何版权。本仓库的说明文字按 CC BY-SA 4.0 提供。数据按原样提供，不做任何担保。如果你是权利人并对某个包有异议，请开 issue，我们会撤下对应的包。
