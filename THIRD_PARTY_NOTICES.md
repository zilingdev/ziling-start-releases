# Third-Party Notices

本软件包含以下可能随包分发的第三方开源组件或数据，其著作权与许可条件归各自作者所有，不受项目专有许可协议影响：

| 组件 / 数据 | 许可协议 | 版权方 | 项目地址 |
| --- | --- | --- | --- |
| React、React DOM、Scheduler | MIT | Meta Platforms, Inc. and affiliates | https://github.com/facebook/react |
| framer-motion | MIT | Framer B.V. | https://github.com/motiondivision/motion |
| Lucide（lucide-react） | ISC | Lucide Contributors | https://github.com/lucide-icons/lucide |
| Word Atlas 词库数据 | CC BY 4.0 | Word Atlas contributors | https://github.com/designfuchen/word-atlas |
| ECDICT 考试标签 | MIT | Copyright (c) 2025 Linwei | https://github.com/skywind3000/ECDICT |

## Word Atlas（英语打字词库）

- **署名**：Word Atlas contributors — CC BY 4.0
- **数据许可**：Creative Commons Attribution 4.0 International（CC BY 4.0），许可全文见 https://creativecommons.org/licenses/by/4.0/ ，来源仓库的 `CONTENT_LICENSE.md` 亦说明词库内容采用该许可（仓库代码与界面为 MIT）。
- **来源**：https://github.com/designfuchen/word-atlas
- **修改说明**：本项目仅取用其纯文本词条，未使用插画、录音、音频、例句、搭配、词族、近反义词与提示。原始 7,298 个词条经筛选后保留 7,206 个纯字母词条（排除 92 个多词与缩写词条），裁剪为每行 `word \t uk \t us \t pos \t zh \t en \t cefr \t topic \t exams` 的 TSV（仅保留首条释义的 `pos / zh / en`，第九列 `exams` 为结合下方 ECDICT 考试标签生成的考试归属），按单词字母序重排后内嵌于 `src/data/typingWords.ts`，并在英语打字弹窗内标注来源、许可与上述修改。
- **内容说明**：词条内容由 Word Atlas 以 AI 生成并自动校验，未逐条人工审校，按现状提供；该词库并非官方雅思词表，与雅思主办方无关。

## ECDICT（英语打字考试标签）

- **署名**：ECDICT — MIT License，Copyright (c) 2025 Linwei
- **数据许可**：MIT License，许可全文见 https://github.com/skywind3000/ECDICT/blob/master/LICENSE （对应仓库提交 `39cfb9672c0906b63569e0453c2e6abfb9ab182a`）。
- **来源**：https://github.com/skywind3000/ECDICT
- **修改说明**：本项目仅读取 ECDICT 词条的考试标签字段（`tag`，取值 `zk / gk / cet4 / cet6 / ky / ielts / toefl / gre`），与 Word Atlas 词条按小写单词匹配后写入 `src/data/typingWords.ts` 第九列 `exams`；未引入 ECDICT 的音标、释义、例句、词频、柯林斯星级、牛津 3000 标记或 BNC / COCA 排名等其他字段，也未引入其程序代码。本地 7,206 个词条中有 6,536 个匹配到至少一个考试标签（唯一未匹配词为 `kitesurfing`），其余 670 个词条考试标签为空；匹配结果及词数统计见弹窗底部署名说明。
- **内容说明**：考试分类按 ECDICT 考试标签整理，仅供备考参考，非官方考纲或官方词表；各考试名称与主办方无关。

```text
MIT License

Copyright (c) 2025 Linwei

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

各开源项目的完整许可文本可在对应项目仓库中查看。若后续引入或更新第三方依赖或数据，请同步更新本文件及（涉及数据时）界面内的署名说明。
