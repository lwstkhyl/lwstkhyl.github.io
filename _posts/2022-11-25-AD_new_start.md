---
layout: mypost
title: AD新项目202609
category: other
subcategory: other-other
---

Systematic characterization of disease-relevant transcription, transcript structures and regulatory mechanisms of human endogenous retroviruses in Alzheimer’s cortex

<!-- more -->

| 数据集                                                                                                                    | 样本量                                                   | 脑区                                     | 建库方法/详细信息                                                          | 用途                                                                      |
| ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | ---------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [GSE157827](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE157827)                                                 | snRNA：12AD+9NC                                          | 前额叶皮层PFC                            | 10x 3′v3                                                                   | 差异表达                                                                  |
| [GSE174367](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE174367)                                                 | snRNA：11AD+7NC<br>snATAC：12AD+8NC<br>191份bulk RNA     | 主要为前额叶皮层PFC，bulk包含多个脑区    | snRNA：10x 3′v3<br>snATAC：10x ATAC v1<br>bulk：SMARTer Stranded Total RNA | snRNA差异表达<br>snATAC染色质开放+TF调控<br>bulk转录结构验证+差异表达验证 |
| [GSE214979](https://ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE214979)                                                     | 同核snRNA-seq和snATAC-seq：7AD+8control                  | DLPFC                                    | 10x Genomics Chromium Next GEM Single Cell Multiome ATAC+Gene Expression   | snRNA差异表达<br>snATAC染色质开放+TF调控                                  |
| [GSE183068](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE183068)                                                 | snRNA：15AD+8control                                     | 额叶皮层                                 | 10x 3′v3                                                                   | snRNA差异表达                                                             |
| [GSE310554](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE310554)                                                 | snRNA：9AD+9control                                      | 前额叶皮层                               | 10x 3′v3.1                                                                 | snRNA差异表达                                                             |
| [GSE303823](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE303823)                                                 | snRNA：4AD+4control                                      | 前额叶、中额回，包含灰质及白质           | 10x 3′v3.1                                                                 | 候补（snRNA差异表达/同脑区独立验证）                                      |
| ~~[GSE222494](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE222494)~~<br>下载时发现无原始fastq                    | snRNA-seq：8sporadic AD+8control+8PSEN1-E280A            | frontal cortex                           | 10x 3′v3.1                                                                 | 候补（snRNA差异表达/同脑区独立验证）                                      |
| [GSE263468](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE263468)                                                 | snRNA-seq：BA9共42供体<br>（低病理17、中间10、高病理15） | BA9前额叶、BA7楔前叶、BA17初级视觉皮层等 | Drop-seq/10x 3′v3/v2<br>含All Nuclei与NeuN富集文库                         | 候补（snRNA差异表达/同脑区独立验证）（因为病理不完全等于AD-NC）           |
| ~~[GSE268599](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE268599)~~<br>下载时发现无原始fastq<br>只有比对后的bam | snRNA-seq：BA46前额叶有32位供体、146个脑区样本           | EC、ITG、BA46 DLPFC、V2、V1              | 去除神经元和少胶后进行10x 3′snRNA-seq                                      | 星胶富集，后续验证用                                                      |
| [GSE237718](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE237718)                                                 | snRNA-seq：29AD+27control                                | temporal cortex                          | 10x 3′v3                                                                   | 跨脑区独立验证（颞叶）                                                    |
| [SRP456327](https://trace.ncbi.nlm.nih.gov/Traces/study/?acc=SRP456327)                                                   | 长读长RNA seq：6AD+6control                              | DLPFC，BA9/46                            | poly(A)富集PCR-cDNA<br>Oxford Nanopore PromethION                          | 转录本结构判定                                                            |
| [GSE282551](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE282551)                                                 | 长读长RNA seq：16NC+14精神分裂症                         | DLPFC BA8/9 cortex                       | PacBio Sequel II/IIe Iso-Seq                                               | 转录本结构判定                                                            |

- 主分析数据：GSE157827的21位+GSE174367的18位+GSE214979的15位+GSE183068的23位+GSE310554的18位，总计约95位供体（54AD+41对照）

![暑假后_26](/upload/md-image/other/暑假后_26.jpg){:width="800px" height="800px"}

### 数据下载

已经下载了GSE157827的snRNA和GSE174367的snRNA+bulkRNA+snATAC数据，继续下载其它数据：使用[GPT生成的下载脚本](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FAD_download_bundle.zip?)

```sh
cd /public/home/GENE_proc/wth/ADnew/AD_download_bundle
module load miniconda3/base
conda activate fastq-download
bash 00_setup.sh  # 把清单和metadata放入用于存放fastq的目录
bash 02a_check_read_structure.sh  # 检查snRNA读段拆分是否完整
nohup bash 01_download_longread.sh > ../logs/longread_parallel.log 2>&1 &  # 长读长：依次下载ONT和PacBio
nohup bash 02_download_snRNA.sh > ../logs/snRNA.log 2>&1 &  # snRNA：依次下载三个新增主队列
# nohup bash 03_download_SEA_AD.sh archive > ../logs/SEA_AD.log 2>&1 &  # SEA-AD：当前研究相关处理后数据归档
nohup bash 03_download_SEA_AD.sh core > ../logs/SEA_AD_core.log 2>&1 &  # SEA-AD中最直接用于reference的数据（SEA-AD下载速度比较慢，优先下载最关键数据）
tail -f /public/home/GENE_proc/wth/ADnew/logs/longread_parallel.log
tail -f /public/home/GENE_proc/wth/ADnew/logs/snRNA.log
tail -f /public/home/GENE_proc/wth/ADnew/logs/SEA_AD_core.log
```

### hERV注释构建

#### 已有注释搜寻

[Telescope](https://github.com/mlbendall/telescope_annotation_db/tree/master/builds/HERV_rmsk.hg38.v2)：
- `genes.gtf`：每个位点的整体范围，可能包含RepeatMasker未匹配的间隔
- `transcripts.gtf`：	位点及其组成片段，片段以exon行表示
  
  一个hERV位点可能由几段被RepeatMasker识别出的片段组成，片段之间存在间隔，`genes.gtf`会用一个连续区间，把这些片段和中间的间隔一起包含进去，而`transcripts.gtf`就只记录片段
  - 这个间隔中实际存在DNA，只是没有被这些已注释的hERV片段覆盖；它可能包含退化后难以识别的hERV序列，也可能包含插入的其他序列
  - `genes.gtf`用于确定“这个位点整体在哪里”，组成片段用于确定“其中哪些区域有重复序列注释支持”
- `families.tsv`：HERV家族、internal模型及相关LTR模型的对应关系
- Telescope已经收录了一部分与internal归在同一位点的LTR，主要需要扩展的是独立LTR，以及未收录的片段或位点

[ERVmap](https://github.com/mtokuyama/ERVmap)：`ref/ERVmap.bed`
- 3220条记录的`strand`全部写为`+`
- 先用于核对位点坐标和收录关系,方向再结合RepeatMasker等资源确定

[RepeatMasker](https://www.repeatmasker.org/)：
- 两组数据：
  - [rmsk.txt.gz](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/rmsk.txt.gz)：完整重复元件表
  - [rmsk.sql](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/rmsk.sql)：说明每一列的名称和类型
- 重点关注：
  - `genoName、genoStart、genoEnd、strand`给出基因组位置
  - `repName、repClass、repFamily、repStart、repEnd、repLeft`：帮助判断它属于什么重复模型，以及是否只是模型的一部分
- 先提取repClass=LTR的宽范围集合，再区分HERV及相关LTR、MaLR和分类不确定的记录
  - 不能只按名称是否包含“HERV”筛选，否则会漏掉大量以LTR、MER、MLT命名的元件
- [Dfam](https://www.dfam.org/home)：可以先获取[Dfam4.0的curated EMBL](https://www.dfam.org/releases/Dfam_4.0/families/Dfam-curated_only-1.embl.gz)文件，用于核对家族信息

[SERVE](https://github.com/janky-yz/SERVE)：来自[《The landscape of hervRNAs transcribed from human endogenous retroviruses across human body sites》](https://link.springer.com/article/10.1186/s13059-022-02804-w)
- `Annotation/*_HERV.gtf`：从GTEx RNA-seq中重建的转录本，包含transcript和exon行
  - 有42个组织GTF，包含10个Brain_*文件。先检查`Brain_BA9_HERV.gtf`、`Brain_Cortex_HERV.gtf`和`Brain_Hippocampus_HERV.gtf`
- `Annotation/HERV_noncoding.bed.gz`：流程使用的基因组候选区域
- [论文Additional file 2](https://media.springernature.com/original/springer-static/esm/art%3A10.1186%2Fs13059-022-02804-w/MediaObjects/13059_2022_2804_MOESM2_ESM.xlsx)：统一hervRNA目录及结构分类

[HERVarium](https://github.com/funcgen/herv-regulatory-map)：来自[《Regulatory Features and Functional Specialization of Human Endogenous Retroviral LTRs: A Genome-Wide Annotation and Analysis via HERVarium》](https://www.biorxiv.org/content/10.64898/2026.02.17.706328v1)，可以直接下载[处理好的数据](https://zenodo.org/records/19593457)
- `HERV_ltr.bed`：重建后的LTR坐标
- `HERV_internal_LTR_map.tsv`：internal与两端LTR的对应关系
- `HERV_LTR_U3_R_U5_catalogue.tsv`：LTR角色、关联internal、置信度及推断依据

[HERVd](https://herv.img.cas.cz/)：在论文[《Current status of human endogenous retrovirus annotation》](https://doi.org/10.1093/bib/bbag062)中作者比较了HERVd、Dfam和RepBase，指出不同资源的差异不仅来自识别能力，也来自如何拆分片段、重建元件和定义家族，可以直接下载[处理好的数据](https://zenodo.org/records/15053079)
- `HERVd_06_24.csv`：补充HERVd记录、结构及碎片信息
- `Table_HERV_classes.csv`：补充internal、LTR和家族分类关系
- `RepeatMasker_from_UCSC_2024.tsv`：对照该研究使用的RepeatMasker版本
- `DFAM_3_8.hits`：后续需要时核查Dfam识别结果
- HERVd文件里面有hg38坐标，以及orientation、subtype、schema、repeatNames、fragmentationScore等字段，可以帮助我们识别“这个记录是LTR还是internal、是否经过碎片整合”

[TEscape](https://www.biorxiv.org/content/10.64898/2026.07.08.737305v1)：提供了[处理好的数据](https://www.bioinfo.mochsl.org.br/tescape/downloads)
- gtf文件包含83193个不同的transcript_id，有标准的transcript和exon记录
- 可加入“外部转录本证据库”，但其中包含LINE、SINE等其他TE，所以要根据实际外显子与hERV/LTR的重叠关系，提取我们需要的部分

~~长读长构建的TE转录本注释~~：来自[《Identification of cell-type-specific, transcriptionally active transposable elements using long-read RNA-sequencing data-based comprehensive annotation》](https://doi.org/10.1186/s44342-025-00048-1)
- 论文的Additional file 2给出了[gtf](https://media.springernature.com/original/springer-static/esm/art%3A10.1186%2Fs44342-025-00048-1/MediaObjects/44342_2025_48_MOESM2_ESM.gtf)，但标准transcript_id缺失，转录本样ID被写在FPKM属性中。需要先检查全表、确认ID恢复规则，再生成规范GTF
- 采用了较严格的定位和TE重叠筛选规则，这可能影响某些重复性较高或宿主基因相关结构的收录
- 这个gtf下载有点难，暂时不用这个数据了

GTEx中TE起始转录本：来自[《Expression spectrum of TE-driven transcripts in human adult tissues》](https://doi.org/10.1186/s13059-025-03898-8)
- 论文[Additional file 2](https://media.springernature.com/original/springer-static/esm/art%3A10.1186%2Fs13059-025-03898-8/MediaObjects/13059_2025_3898_MOESM2_ESM.xls)提供TE起始转录本及组织表达，可以筛选涉及LTR/ERV及脑组织的记录
- [Additional file 3](https://media.springernature.com/original/springer-static/esm/art%3A10.1186%2Fs13059-025-03898-8/MediaObjects/13059_2025_3898_MOESM3_ESM.xls)进一步分析组织特异转录本，添加了组织背景
- 这项研究关注的是转录起点落在TE中的已注释转录本，使用GENCODE v26和GTEx数据分析其组织表达，能帮助我们补充“某个LTR可能参与宿主基因替代起始”的已有记录
- 这里的表达量主要来自完整转录本，并不等同于直接测量LTR启动子的活性

[HERVdb](https://datadryad.org/dataset/doi:10.5061/dryad.6t1g1jxf6)：
- 整合DIGS、RepBase和RetroTector，并提供位点ID及历史别名、层级分类、不同方法的支持信息、前病毒/solo-LTR等结构标签
- 特别适合帮助我们建立名称对应表
- 涉及hg19来源，因此必须核对genome_version并处理坐标转换

还有一些适合用于局部验证的补充资料：
- 家族精细研究，例如2026年的[HERV-K HML-2直接RNA测序研究](https://doi.org/10.1186/s13100-026-00400-4)，提供了HML-2剪接及读穿结构，部分代表性reads也存入GenBank
- 转录端点资源：
  
  | 资源                                                         | 提供什么                           | 在本项目中的用途                    |
  | ------------------------------------------------------------ | ---------------------------------- | ----------------------------------- |
  | [FANTOM5的hg38重处理数据](https://fantom.gsc.riken.go.jp/5/) | CAGE起始位点及组织信号             | 检查LTR附近是否存在独立的5′起始支持 |
  | [PolyASite v2.0](https://polyasite.unibas.ch/atlas)          | 专门3′端测序汇总的poly(A)位点      | 检查转录终止位置                    |
  | [PolyASite v3.0](https://polyasite.unibas.ch/atlas_sc)       | 从单细胞3′测序推断的位点及组织信息 | 补充组织、细胞背景                  |

- [TE-Seq](https://link.springer.com/article/10.1186/s13100-025-00381-w): 一个TE元件识别的RNA-seq pipeline，它区分solo-LTR、不同LTR–internal组合，并记录宿主基因位置关系，可以借鉴这些检查项，继续使用当前确定的比对和计数体系

---

数据下载：[Windows下载](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FHERV_Windows_download_20261029.zip?)

```sh
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Download-HERV.ps1 -Root "D:\ADnew\reference\herv_annotation" -IncludeOptional
$annoRoot = (Get-Location).Path
# 删除逐文件校验记录和未完成下载残留
Get-ChildItem -LiteralPath $annoRoot -Recurse -File |
    Where-Object { $_.Name -match '\.(sha256|md5|part)$' } |
    Remove-Item
# 删除下载记录和普通说明
$removeFiles = @(
    "download_report.tsv",
    "manual_resources.tsv",
    "README_zh.md",
    "resources.tsv",
    "SHA256SUMS.txt",
    "Dfam\relnotes.txt",
    "FANTOM5\00_readme_CAGE_peaks.txt",
    "FANTOM5\00_readme_expression.txt",
    "FANTOM5\00_readme_hg38.txt",
    "HERVdb\README.md"
)
foreach ($file in $removeFiles) {
    Remove-Item -LiteralPath (Join-Path $annoRoot $file) -ErrorAction SilentlyContinue
}
```
还需要手动下载：

| 资源                                                                  | 操作                                                                         |
| --------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| [HERVdb](https://datadryad.org/dataset/doi%3A10.5061/dryad.6t1g1jxf6) | 下载`dryad_HERVdb_08062026.xlsx`和`README.md`，放入`HERVdb`文件夹            |
| [PolyASite v2.0](https://polyasite.unibas.ch/atlas)                   | 选择人类、GRCh38，下载cluster BED并保留说明和样本信息，放入`PolyASite`文件夹 |

最后导入服务器的`/public/home/GENE_proc/wth/ADnew/reference/herv_annotation/`

---

我们研究的三个层次：

| 层次   | 它回答的问题                    | 一个典型例子                          |
| ------ | ------------------------------- | ------------------------------------- |
| 片段   | 哪些碱基属于哪个重复模型？      | 一个LTR12C片段                        |
| 位点   | 哪些片段可以归为同一个元件？    | 两端LTR及中间internal组成的候选前病毒 |
| 转录本 | 实际RNA包含哪些区域、怎样连接？ | 从LTR起始并剪接到宿主基因的RNA        |

- 一个hERV位点可以产生多种RNA
- 一个RNA也可以包含两个hERV位点，或者同时包含hERV与其他TE
- 不能因为两个hERV出现在同一条RNA里，就把它们合并为一个基因组位点
- 这也是为什么我们要保留“位点–转录本关系表”，而不能只做一张不断扩展坐标的GTF

**第一步：固定范围和版本，建立原始资源登记表**

| 范围                    | 处理方式                     |
| ----------------------- | ---------------------------- |
| HERV内部区域及相关LTR   | 主体收录                     |
| MaLR等相关LTR逆转座元件 | 保留并单独标记，便于后续选择 |
| LINE、SINE、DNA转座子   | 可作为背景注释，保持各自类别 |

- 每份文件记录下载地址、版本、基因组版本、坐标规则、原始ID、处理方法和数据来源

**第二步：统一坐标、方向和名称**
- 坐标统一到与你长读长比对一致的GRCh38参考
- 分析用区间统一采用BED规则`0起点，左闭右开：[start, end)`
- 方向需要保存两列：
  - 元件方向：重复序列或前病毒在基因组中的方向
  - RNA方向：观察到的转录方向

**第三步：以RepeatMasker片段为底表，逐一添加Telescope、HERVd、ERVmap和HERVarium的对应关系**
- 首先判断两个记录是不是在描述相同的重复片段。需要同时检查位置、重叠比例、方向、模型名称，以及是否存在嵌套插入
- 然后判断多个片段能否组成一个位点
  - 同一internal被拆成几段时，检查其在参考模型中的位置是否连续
  - LTR与internal是否在方向和家族关系上合理
  - 中间是否插入其他TE，造成注释被切开
  - 不同资源是在描述同一个元件，还是把相邻元件错误连在一起
- 对于LTR，至少区分：
  
  | 标签             | 含义                           |
  | ---------------- | ------------------------------ |
  | 已关联的5′/3′LTR | 有合理的internal对应关系       |
  | solo-LTR候选     | 当前支持其为独立LTR            |
  | 未确定关系的LTR  | 尚不能排除退化前病毒或配对遗漏 |
  | 复杂结构         | 存在嵌套、共享或多个候选关系   |

**第四步：把已有RNA和长读长结果接入**
- 可以先导入SERVE、TEscape及其他公开转录本，我自己的等结果完成后，再接入同一套表
- 核心操作是：用转录本的实际外显子与hERV片段相交
- 需要区分以下情况：

  | 观察结果                   | 我们可以怎样记录                    |
  | -------------------------- | ----------------------------------- |
  | RNA外显子包含hERV/LTR      | 有该区域被转录的证据                |
  | RNA从LTR附近开始           | hERV/LTR起始候选，继续检查5′完整性  |
  | 宿主外显子连接到hERV       | 宿主基因相关转录本                  |
  | hERV只位于被剪掉的内含子中 | 不能据此认定成熟RNA包含hERV         |
  | 未剪接read覆盖内含子hERV   | 单独记录前体RNA或内含子滞留相关证据 |

  相同剪接链的转录本可以建立对应关系，但5′和3′端差异仍需保留。特别是“从上游宿主基因开始”与“从LTR开始”，可能具有相同的下游剪接结构，却对应不同解释
- 如果可以的话，记录证据来自本研究脑组织、外部脑组织还是其他细胞

**第五步：分别评价位点、RNA结构和起始证据**

| 评价维度   | 主要检查内容                                       |
| ---------- | -------------------------------------------------- |
| 位点身份   | 坐标、家族及组成是否明确，有无资源冲突             |
| RNA结构    | 定位是否可靠，外显子和junction是否有支持           |
| 端点完整性 | 是否可能截短、内部引物起始，是否有CAGE/poly(A)支持 |
| 样本重复性 | 是否跨样本、供体或平台出现                         |
| 组织相关性 | 是否在脑组织或本研究样本中得到支持                 |

**第六步：分别生成RNA参考与计数参考**

| 文件              | 保存内容                               | 使用位置                               |
| ----------------- | -------------------------------------- | -------------------------------------- |
| RNA转录本GTF      | 完整外显子、真实剪接关系及宿主基因连接 | 转录本比较、结构展示、提供可信剪接信息 |
| hERV计数GTF       | 归属于各hERV位点的实际计数区间         | Stellarscope等位点计数                 |
| 位点–转录本关系表 | 两类对象如何对应                       | 汇总证据和解释结果                     |

- 例如，一条RNA从LTR起始，随后连接三个宿主外显子。RNA参考应保存整条结构；hERV区域计数则应明确哪些区间归属于hERV，避免将宿主基因其他外显子的信号全部算作hERV区域表达

**第七步：在正式分析前用同一批小规模样本、同一套比对结果比较计数结果**
- 原Telescope注释
- RepeatMasker中属于本研究范围的LTR/ERV片段
- 整合后的位点注释

| 检查项           | 要回答的问题                                      |
| ---------------- | ------------------------------------------------- |
| 新增检出位点     | 补充资源实际增加了什么？                          |
| 原有位点计数变化 | 是否因拆分、归属变化或候选竞争而改变？            |
| LTR重复归属      | 同一LTR是否同时作为前病毒组成部分和独立位点计数？ |
| 宿主基因重叠     | 新信号是否主要来自宿主外显子或前体RNA？           |
| 定位歧义         | 新增位点是否缺少足够的区分信息？                  |
| 人工检查         | 随机和分层抽取的位点是否符合实际覆盖与结构？      |

#### 已有注释初步整合

##### try1

[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FHERV_annotation_steps12_20261029.zip?) \| [结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fstep12_res.zip?)

```sh
module load miniconda3/base
conda create -n herv-annotation -c conda-forge python=3.11 openpyxl xlrd -y
cd /public/home/GENE_proc/wth/ADnew/reference/HERV_annotation_steps12_20261029
# 验证文件完整性
sbatch run_step.sbatch 1
# 执行完之后：
python -m json.tool \
  /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/work/01_registry/audit_summary.json  # `failed`应为0
# 统一坐标、方向和记录ID
sbatch run_step.sbatch 2
```

| 输出目录或文件                                    | 内容                                  |
| ------------------------------------------------- | ------------------------------------- |
| `work/02_standardized/genomic/`                   | 各资源独立的标准化区间                |
| `work/02_standardized/transcripts/`               | RNA GTF、外显子BED及转录本目录        |
| `work/02_standardized/tables/`                    | 家族关系、Excel文本表及表达矩阵列信息 |
| `work/02_standardized/pending/`                   | HERVdb的hg19原始坐标                  |
| `work/02_standardized/rejected_records.tsv.gz`    | 无法匹配参考等记录及具体原因          |
| `work/02_standardized/normalization_summary.json` | 转换结果汇总                          |

代码具体说明：
- 1：建立登记表
  
  | 字段                           | 含义                                        |
  | ------------------------------ | ------------------------------------------- |
  | `assembly`                     | 参考基因组版本，例如GRCh38或hg19            |
  | `coordinates`                  | 原文件采用的坐标规则                        |
  | `resource_role`                | 描述的是基因组位点、重复片段，还是RNA转录本 |
  | `source_version`、`source_url` | 来源版本和获取地址                          |
  
  ```py
  result.update(
      relative_path=rel,
      source_version=source.get('version', ''),
      source_url=source.get('url', '')
  )
  result.update({
      key: convention.get(key, '')
      for key in ['assembly', 'coordinates', 'resource_role']
  })
  write_json(
      out / 'audit_status.json',
      {'ready_for_step2': summary['failed'] == 0}
  )
  ```
- 2.1：统一坐标
  
  对于GTF，核心转换等价于：

  ```py
  start0 = int(x[3]) - 1
  end0 = int(x[4])
  ```

  `x[3]`和`x[4]`分别是GTF的第4、5列，即起点和终点

  | 数据类型            | 转换为分析用BED时的处理 |
  | ------------------- | ----------------------- |
  | GTF                 | 起点减1，终点不变       |
  | 已采用BED规则的区间 | 起点、终点均不变        |
  | HERVd、GTEx TE-TSS  | 按已核实的规则，起点减1 |
  | 输出的RNA GTF       | 继续保留1起点、两端包含 |

- 2.2：统一染色体名称、检查区间，并处理方向

  ```py
  name = self.aliases.get(str(chrom))
  if name is None:
      return None, 'sequence_not_in_reference'
  if start < 0 or end <= start:
      return None, 'invalid_interval'
  if end > self.lengths[name]:
      return None, 'out_of_bounds'
  ```

  先通过别名表统一染色体名称，例如将`1`对应到`chr1`，再检查区间是否合法、是否超过染色体长度。不能匹配的记录写入`rejected_records.tsv.gz`，并注明原因

  ```py
  strand = {'C': '-', 'F': '+'}.get(strand, strand)
  if strand not in ('+', '-', '.'):
      strand = '.'
  ```
  
  这里主要处理HERVd的`F/C`方向表示。ERVmap因为全是+所以采用单独规则：标准化方向写成`.`，同时保留原始`+`，等待后续核实
- 2.3：添加来源前缀，并保留原始信息

  ```py
  record_id = source + '::' + str(source_id)
  gene_id = source + '::' + old_gene
  tx_id = source + '::' + old_tx
  ```

  例如，某条TEscape转录本会得到`TEscape::原始ID`这样的标准化ID，便于辨认来源，减少不同资源之间的ID冲突
- 2.4：按记录含义分别保存，并处理特殊格式
  - RepeatMasker：保留LTR及分类不确定的LTR记录，为后续筛选hERV及相关元件准备候选集合，此时仍保留MaLR等标签
  - Telescope的`genes.gtf`用于保存位点整体范围，`transcripts.gtf`中的`exon`用于保存重复片段
  - SERVE、TEscape等RNA注释则另外保存GTF和外显子BED
  
  ```py
  # RepeatMasker
  if x[11] not in ('LTR', 'LTR?'):  # x[11]是重复序列类别
      continue
  # Telescope
  kind = 'locus_span' if feature == 'gene' else 'repeat_block_not_RNA_exon'
  ```
- 两个特殊资源：
  - LongRead_TE_2025：从误写的`FPKM`属性中恢复可唯一识别的转录本ID，标记修复情况；含义不清的`FPKM`属性省略
  - HERVdb：保留hg19原始坐标，放入`pending/`，待核实起点规则后再转换到hg38

---

**初步确定参考基因组**：
- 使用[GRCh38.primary_assembly.genome.fa](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_49/GRCh38.primary_assembly.genome.fa.gz)和[gencode.v49.primary_assembly.annotation.gtf](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_49/gencode.v49.primary_assembly.annotation.gtf.gz)的组合
- 之前使用`GRCh38.p14.genome.fa`属于包含染色体、scaffold、patch和替代单倍型的全组装版本，而`primary assembly`版本保留主要染色体及未定位、未放置的scaffold，排除patch和替代单倍型。为减少hERV本身重复较多带来的额外比对歧义，选择没有替代序列`_alt`的primary assembly版本

```sh
# 下载数据
mkdir -p /public/home/GENE_proc/wth/ADnew/reference/GRCh38_gencode49_primary
cd /public/home/GENE_proc/wth/ADnew/reference/GRCh38_gencode49_primary
base_url=https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_49
curl -fL --retry 5 -C - -o GRCh38.primary_assembly.genome.fa.gz \
  "$base_url/GRCh38.primary_assembly.genome.fa.gz"
curl -fL --retry 5 -C - -o gencode.v49.primary_assembly.annotation.gtf.gz \
  "$base_url/gencode.v49.primary_assembly.annotation.gtf.gz"
gunzip GRCh38.primary_assembly.genome.fa.gz
gunzip gencode.v49.primary_assembly.annotation.gtf.gz
sha256sum GRCh38.primary_assembly.genome.fa \
  gencode.v49.primary_assembly.annotation.gtf > reference.SHA256SUMS.txt
# 建立FASTA索引
module load miniconda3/base
conda activate ad-longread
samtools faidx GRCh38.primary_assembly.genome.fa
# 补做第二步的参考兼容性检查
cd /public/home/GENE_proc/wth/ADnew/reference/HERV_annotation_steps12_20261029
sbatch run_step.sbatch 2 \
  --fai /public/home/GENE_proc/wth/ADnew/reference/GRCh38_gencode49_primary/GRCh38.primary_assembly.genome.fa.fai \
  --out /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/work/02_standardized_primary
```

[结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fstep12_res_new.zip?)

---

**整合多种注释**：[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FHERV_annotation_step3_20261030.zip?)
- 保留Telescope骨架：14267个位点及55897个组成重复块全部保留，继续使用原ID
  - 重复块：一个hERV位点里，单独记录了起止坐标的一段重复序列。一块可以是一段LTR，也可以是一段内部序列（如果内部序列在注释中被分成几段，每段就各记为一块）
  
  比如，`HARLEQUIN_6p21.31`是一个位点，表里的`blocks=7`表示它由7段带坐标的区间组成。从最左边到最右边的总跨度是5,947bp，这7段合起来实际覆盖5,569bp，块之间的空档共378bp
- 归属RepeatMasker片段：根据方向、模型名称和实际重复块覆盖比例建立对应；剩余片段生成新增重复单元候选，分别标记ERV、MaLR、其他LTR和未确定类别
- 关联其他基因组来源：对接ERVmap、HERVarium和HERVd，保留边界、分类、配对及归属冲突
- 关联外部RNA：使用SERVE、TEscape和LongRead_TE_2025的实际外显子建立关系，分别记录同向、反向、方向未知及仅位于内含子中的情况

```sh
cd /public/home/GENE_proc/wth/ADnew/reference/HERV_annotation_step3_20261030
bash submit_step3.sh
```

实现过程：
- 保留Telescope已经定义的位点，同时保存每个位点内部的实际重复块
  - `genomic/Telescope_loci.bed.gz`记录一个位点的整体位置、方向和原始ID，`genomic/Telescope_segments.bed.gz`记录这个位点由哪些重复片段组成
    
    假设某个位点为：

    | 内容           | 区间         |
    | -------------- | ------------ |
    | 位点整体跨度   | `[100,1000)` |
    | 一个LTR块      | `[100,200)`  |
    | 一个internal块 | `[300,700)`  |
    | 另一个LTR块    | `[900,1000)` |

    整体跨度是900bp，实际重复块合计覆盖600bp，中间还有300bp没有被这些块覆盖。代码分别记录`block_union_bp = 600`和`span_gap_bp = 300`
  - 本轮保留了14,267个位点和55,897个重复块，主要写入`genomic/loci.tsv.gz`（位点整体信息）和`genomic/locus_blocks.tsv.gz`（位点内部的实际重复块）
- 判断每条RepeatMasker片段能否归入已有Telescope位点，剩余片段再形成新增候选
  
  ```py
  hits = defaultdict(list)
  for block in baseline_index.query(chrom, start, end):
      if block.strand == strand and block.model == model:
          hits[block.key].append((max(start, block.start), min(end, block.end)))
  strong = {
      key: covered_bp(value)
      for key, value in hits.items()
      if covered_bp(value) / (end - start) >= RULES['telescope_fragment_min_coverage']
  }
  ```
  
  要求同时满足：染色体位置相交、方向相同、规范后的模型名称相同、同一位点的匹配块覆盖该RepeatMasker片段至少80%
  - “模型”：重复序列参考模板，即RepeatMasker用来识别重复片段的参考DNA序列。同一种模板可以对应基因组上许多不同位置的拷贝
    - 在RepeatMasker表中，`repName`例如LTR7是模板名称（其实就是所属家族名），`repStart`、`repEnd`、`repLeft`是模板上的匹配坐标及剩余长度信息
  - 覆盖比例=`片段与该位点同向、同模型重复块的交集并集长度`/`RepeatMasker片段长度`
    
    例如，一个100bp片段有90bp被符合条件的重复块覆盖，就达到90%
  - 代码根据符合条件的位点数标记：
  
    | 情况         | 输出标签                         | 处理方式                   |
    | ------------ | -------------------------------- | -------------------------- |
    | 只有一个位点 | `unique_baseline_match`          | 记录唯一归属               |
    | 多个位点     | `ambiguous_baseline_match`       | 保留全部归属，并进入复核表 |
    | 没有位点     | 后续标记为`additional_candidate` | 进入新增候选构建           |

  - 新增候选构建时，按染色体、链向和规范模型分组，尝试连接基因组上间隔0–100bp的相邻片段，并要求模型的起点和终点均沿该链方向继续推进。按模型坐标递增顺序，用后一段的模型起点减前一段的模型终点，代码接受−20至100的差值（最多重叠21bp、最多间隔99bp）
  
    最终将672,419条片段组织成656,402个新增候选
  - 按`repeat_family`分配范围标签：
    
    | `scope`            | 当前判断依据             |
    | ------------------ | ------------------------ |
    | `core_ERV`         | 家族为ERV1、ERVK或ERVL   |
    | `related_MaLR`     | 家族名称包含MaLR         |
    | `other_LTR`        | 家族名称包含Gypsy        |
    | `unclassified_LTR` | 其余尚不能确定范围的记录 |
    
  - 已有Telescope位点的边界和重复块保持原样，RepeatMasker片段通过关系表与其关联
- 把其他基因组来源对应到上述目录，并保留来源之间的分歧：ERVmap、HERVarium和HERVd逐条与目录的实际重复块相交，记录关系

  ```py
  bp = covered_bp(overlaps[key])  # 交集并集长度：重叠区域去重后的总长度
  source_fraction = bp / (end - start)  # 交集并集长度/来源记录跨度
  target_fraction = bp / covered_bp(  # 交集并集长度/目录位点的重复块并集长度
      (block.start, block.end) for block in locus.blocks
  )
  ```
  - 对于HERVd和ERVmap：
    - `same_component_candidate`：来源记录与目录位点同向、模型匹配，且两个比例都至少为80%
    - `same_locus_span_candidate`：HERVd记录同向、模型匹配，且双方整体跨度的相互覆盖比例均≥80%
    - `span_match_direction_unverified`：ERVmap记录的双方整体跨度相互覆盖比例均≥80%；方向仍未核实
    - 如果一条来源记录对应多个候选，程序记录歧义
    - 如果完全没有重复块交集，则标记`no_block_overlap`，仍在状态表中保留原始记录。当前代码不会仅凭这条来源记录的整体跨度，新建一个目录位点
  - HERVarium还做了两项专门处理：
    - 核对它的LTR BED和catalogue：相同来源ID必须具有完全一致的坐标和方向，才能建立一一对应
    - 检查来源已经给出的internal–LTR配对，包括染色体、方向、5′/3′相对位置、计算距离、模型关联，以及原始角色标签，写入`relations/HERVarium_pair_links.tsv.gz`
  - 结果保存在`relations/source_locus_links.tsv.gz`和`relations/source_record_status.tsv.gz`
- 检查外部RNA的外显子是否真正覆盖目录中的重复块：使用SERVE、TEscape和LongRead_TE_2025数据集
  - 每个资源读取两类输入：`transcripts/资源名.transcripts.tsv.gz`和`transcripts/资源名_exons.bed.gz`
  - 将外显子归到转录本，检查染色体、方向及外显子行数，然后合并重叠区间

    一个转录本可以关联多个位点，一个位点也可以关联多个转录本
  - 对每个“转录本—位点”组合：
  
    | 字段                   | 含义                                  |
    | ---------------------- | ------------------------------------- |
    | `overlap_union_bp`     | RNA外显子与该位点重复块的交集并集长度 |
    | `RNA_exonic_fraction`  | 交集长度÷RNA外显子总长度              |
    | `locus_block_fraction` | 交集长度÷该位点重复块总长度           |
    | `strand_relation`      | RNA与元件同向、反向或方向未知         |

    例如，RNA外显子总长2,000bp，某个位点的重复块总长500bp，两者交集300bp，则两个比例分别为15%和60%。这些比例可以帮助区分“RNA仅包含一小段重复序列”和“RNA覆盖了该重复单元的大部分区域”
  - 最后，程序给转录本生成两种结构ID
    - `structure_id`：包含染色体、方向和完整外显子区间，因此不同起止端会得到不同ID
    - `splice_chain_id`：只包含内含子链；起止端不同但剪接位点相同的转录本可以共享这个ID。单外显子转录本不生成剪接链ID
  
  结构记录保存在`transcript_structures.tsv.gz`，外显子关联保存在`exonic_links.tsv.gz`


[结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fstep3_res.zip?)
- 共有670669个单元，包括14267个Telescope位点和656402个新增候选
  - 这个总数包含大量重复片段、LTR及MaLR等候选，需要经过结构整理才能形成最终计数参考
- 三个外部RNA资源的结果也符合预期：
  
  | 资源             | 输入转录本 | 有外显子交集的转录本 |
  | ---------------- | ---------: | -------------------: |
  | SERVE            |     206884 |               206714 |
  | TEscape          |      83193 |                13768 |
  | LongRead_TE_2025 |     595755 |               244026 |
- 一些待复核的事项：

  | 待复核事项                                 |    数量 |
  | ------------------------------------------ | ------: |
  | RepeatMasker片段对应多个Telescope位点      |     6条 |
  | 原Telescope位点之间的重复块重叠            |   103对 |
  | 新增候选与Telescope重复块重叠              |   859对 |
  | 新增候选之间的重复块重叠                   | 12567对 |
  | HERVarium原始solo记录与同向Telescope块重叠 |  2402条 |
  | HERVarium配对未获当前家族关系表支持        |  9217条 |

---

**结构复核**：[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FHERV_annotation_step4_20261031.zip?)
- 读取第三步的位点、重复块、来源关系和外部RNA外显子关系，并核对FAI及输入文件的SHA-256
- 第二步的家族表和HERVarium原始区间也参与核对

```sh
cd /public/home/GENE_proc/wth/ADnew/reference/HERV_annotation_step4_20261031
sbatch run_step4.sbatch  # /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/work/04_structure_review/
```

- 判断两个目录单元是否是同一个注释表示：`review_rules.py`中的`component_geometry()`先按规范后的重复模型和组成角色分组，再合并各组内部的区间。`identity_geometry()`把这组区间和染色体、方向、位点外层边界一起用于比较
  
  ```py
  def component_geometry(blocks):
      parts = defaultdict(list)
      for block in blocks:
          parts[(block.model, block.role)].append((block.start, block.end))
      return tuple((model, role, tuple(merged(values))) for (model, role), values in sorted(parts.items()))
  def identity_geometry(locus, blocks):
      return locus['chrom'], locus['strand'], int(locus['start0']), int(locus['end0']), component_geometry(blocks)
  ```

  例如，A把`[100,200)`写成一个LTR块，B把它写成`[100,150)`和`[150,200)`两个同模型、同角色的块。若其余组成、外层边界和方向也一致，两种写法合并后的几何相同。主脚本将完整几何相同的单元列入`exact_annotation_aliases.tsv`，优先选Telescope ID作为建议代表
- 用实际重复块重算重叠和包含：主脚本从第三步的`review/genomic_flags.tsv.gz`取出已标记的`locus_pair`并对无序配对去重，`assess_overlap()`分别算两侧重复块并集的交集，以及其中可由同模型块配对解释的碱基并集

  ```py
  overlap = intersections([(x.start, x.end) for x in left_blocks], [(x.start, x.end) for x in right_blocks])
  bp = covered_bp(overlap)
  a_bp = covered_bp((x.start, x.end) for x in left_blocks)
  b_bp = covered_bp((x.start, x.end) for x in right_blocks)
  fraction_a, fraction_b = bp / a_bp, bp / b_bp
  ```

  `fraction_A`和`fraction_B`的分母分别是A、B各自的重复块并集长度。`same_model_overlap_bp`按相交块的规范模型名是否相同计算，`role_pairs`另记相交块的角色，例如`LTR/LTR`或`internal/LTR`。`span_relationship`独立记录外层跨度的包含、相等或交叉

  | `assessment`                      | 实际判断                                               | 本次配对数 |
  | --------------------------------- | ------------------------------------------------------ | ---------: |
  | `opposite_orientation_overlap`    | 实际块相交且方向相反，方向判定优先                     |      2,339 |
  | `unknown_orientation_overlap`     | 实际块相交且至少一侧方向未知                           |          0 |
  | `exact_annotation_duplicate`      | 同向，且4.1中的完整几何一致                            |          0 |
  | `different_model_overlap`         | 同向，重叠中同模型碱基为0                              |      4,767 |
  | `same_model_contained_annotation` | 全部重叠碱基同模型，且覆盖较小单元的全部重复块         |          4 |
  | `high_reciprocal_model_overlap`   | 两侧覆盖率都≥80%，且交集中≥80%是同模型，前面的分类优先 |          1 |
  | `mixed_model_overlap`             | 剩余配对中，交集仅一部分同模型                         |          2 |
  | `partial_model_overlap`           | 剩余配对中，交集全部同模型                             |      6,416 |

  例如，chr6上的`HC_976f71209d219a0d9283`和`HC_e51fa5391828b140d962`相交29bp，29bp全是同模型。两侧重复块分别长35bp和33bp，覆盖率为82.86%和87.88%。程序把这对标为`high_reciprocal_model_overlap`，作为两个有重叠的候选单元进入人工复核。13,529对实际块重叠包括103对Telescope–Telescope、859对Telescope–新增候选和12,567对新增候选–新增候选

  程序另外遍历至少含一个Telescope位点的跨度相交对。比如`HC_6e4b77a3e0e0fbe59c8b`位于`ERV316A3_10p11.1a`的外层跨度内，两者的实际块相交为0bp，写入`span_only_context.tsv.gz`。此类关系有4,775对，表示区间位置背景
- 复核RepeatMasker多归属和HERVarium的solo标签
  - **RepeatMasker多归属**：从`fragment_locus_links.tsv.gz`取出第三步的`ambiguous_baseline_match`，将同一片段的所有父位点换算成4.1中的建议代表ID。如果代表ID只剩一个，歧义可以用完整注释等价解释，否则标为`parent_ambiguity_remains`。本次6条均保留多个父位点。例如`RF_dbb6b46aeadec3981620`这条`MLT2B5`片段在`chr1:[9302226,9302644)`，同时对应`ERVLB4_1p36.22`和`ERVL_1p36.22a`。两个ID和对应代表ID都写入`ambiguous_fragments.tsv.gz`
  - **HERVarium的solo标签**：从第三步已标记的原始solo记录出发，逐个比较同向Telescope位点。`solo_component_status()`把交集分为同模型LTR、internal块和其他块，分别计算去重后的碱基数。判定的分母是HERVarium这条LTR的整段长度

  ```py
  matching_bp = covered_bp(same_ltr)
  if matching_bp / (end - start) >= 0.8:
      category = 'solo_label_matches_baseline_LTR_component'
  elif matching_bp:
      category = 'solo_label_partly_overlaps_matching_LTR'
  elif internal:
      category = 'solo_label_overlaps_internal_block'
  else:
      category = 'solo_label_other_model_overlap'
  ```

  2,402条原始solo记录进入复核。本次明细中，1,898条关系达到80%阈值，其中1,651条覆盖100%。另有93条仅部分覆盖同模型LTR，133条归入internal重叠，278条归入其他块重叠。例如`ERV316A3_10q25.1k`的一个同向`ERV3-16A3_LTR`块覆盖了HERVarium一条solo记录的全部329bp。`solo_role_review.tsv.gz`同时记录来源的`raw_role=solo`和它与Telescope组成块的关系，供后续检查这一LTR的结构归属
- 核查HERVarium的internal–LTR配对：`family_pair_status()`用`family_model_links.tsv`分别检查internal模型、LTR模型及两者的组合。`family_assessment`细分家族表覆盖情况。`source_pair_review`沿用第三步的复合标记，其中可以同时包含染色体或链向冲突、位置或距离分歧、来源角色分歧以及家族表未支持配对。`source_distance_bp`取第三步根据实际区间算出的间距

  | `family_assessment`                        | 实际判断                                 | 本次记录数 |
  | ------------------------------------------ | ---------------------------------------- | ---------: |
  | `listed_family_association`                | 当前家族表列出了这对组合                 |     14,818 |
  | `known_models_without_listed_association`  | 两个模型均在各自的模型集合中，组合未列出 |      4,639 |
  | `internal_model_missing_from_family_table` | internal模型缺项                         |        687 |
  | `LTR_model_missing_from_family_table`      | LTR模型缺项                              |      3,881 |
  | `both_models_missing_from_family_table`    | 两个模型均缺项                           |         10 |

  对后四类共9,217条配对，`alternative_partners()`查询internal的原配对侧。候选需同染色体、同链、处于该侧且与internal区间分离，模型也需出现在当前允许配对列表。正链5′侧在左、3′侧在右，负链相反。默认索引窗口为10kb，使用半开区间，因此可返回的候选间距为0至9,999bp。主脚本排除原LTR ID，将候选按距离和ID排序写入`alternative_LTR_partners.tsv.gz`。8,177条在该范围内无候选，844条有1个，196条有多个。候选和原配对分别存列，`shared_LTR_links.tsv.gz`另记1,307个被多个不同internal记录共用的来源LTR
- 记录RNA和来源证据，写出v0.2
  - **RNA关系**：从三种外部RNA的`exonic_links.tsv.gz`中筛选`overlap_union_bp ≥ 20`的关系，按来源和`same`、`opposite`、`unknown`分别计数。另统计`SERVE_brain_same_ge20_links`和`observed_5prime_in_LTR_same_ge20_links`。前者要求SERVE记录有`external_brain`标签且与元件同向。后者要求观察到的RNA 5′端落在该同向位点的LTR块里。较短关系仍可在第三步明细中查到。计数单位是RNA–位点关系，端点字段表示外部RNA模型的几何位置
  - **来源独有记录**：`no_block_overlap`的来源记录单列到`source_only_review.tsv.gz`。其中有ERVmap 7条、HERVarium internal 2,742条、HERVarium LTR catalogue 13,385条和HERVd 14,908条。`overlapping_unit_spans_only`给出可能相交的外层跨度，方便后续回查
  - **目录状态**：`04_review_structures.py`逐行写出原目录字段，再添加`identity_review`、`structure_review`、`overlap_assessments_json`、`source_review_flags_json`及RNA计数。前两项分别看实际块重叠与来源结构标记，`count_reference_action`按重叠、等价别名、Telescope基线、新增候选的次序给出后续处理提示

  例如，有非等价块重叠时，`identity_review`为`block_overlap_requires_review`。单元收到solo、未列家族配对或共享LTR的标记时，`structure_review`为`source_structure_claims_require_review`。对这些来源记录进行位点映射时，代码还会查找同链、同模型且与单个重复块相交≥20bp的单元

  | 输出文件                                                       | 每行或每份的含义                                                          |
  | -------------------------------------------------------------- | ------------------------------------------------------------------------- |
  | `catalogue_v0.2.tsv.gz`                                        | 一个目录单元，附身份、结构、来源和RNA复核字段                             |
  | `unit_overlap_review.tsv.gz`、`span_only_context.tsv.gz`       | 一对有实际块重叠的单元，或一对只有外层跨度相交的单元                      |
  | `exact_annotation_aliases.tsv`、`ambiguous_fragments.tsv.gz`   | 完整几何等价的建议代表，或多归属片段的父位点清单                          |
  | `solo_role_review.tsv.gz`、`family_pair_review.tsv.gz`         | 一条solo记录与基线位点的关系，或一条来源internal–LTR配对                  |
  | `alternative_LTR_partners.tsv.gz`、`shared_LTR_links.tsv.gz`   | 一个探索窗口内的替代候选，或一个被多个internal共用的来源LTR               |
  | `source_only_review.tsv.gz`                                    | 一条无目录重复块交集的来源记录                                            |
  | `review_examples.tsv`、`review_example_regions.bed`            | 每类最多10个可复查案例及其浏览区间，区间两侧各加500bp并限制在染色体范围内 |
  | `step4_summary.json`、`step4_summary.tsv`、`review_bundle.zip` | 数量和校验结果，以及关系明细回传包                                        |

  结果写出670,669个目录单元，包括14,267个Telescope基线位点，共对应728,316个原始重复块。实际块重叠涉及25,638个单元，13,633个单元带来源结构复核标记。两种状态可同时出现在同一单元上。`step4_summary.json`中25项检查均通过，其中包括逐个读取本轮9个gzip输出并核对压缩完整性

[结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fstep4_res.zip?)
- 6条多归属片段应按共享LTR处理：每条都是两个旧位点共用同一段LTR，而两个位点各有独有的internal块。例如，chr6的`MLT2B3`夹在`ERVL_6q16.1a`和`HERVL_6q16.1a`的internal块之间
- solo冲突可以按实际覆盖拆开处理：2402条记录中，1651条的全段已被同向、同模型的Telescope LTR块覆盖，可作为已有组成块的来源佐证
- 家族表缺项里有一批可以直接补足：3881条LTR模型缺项中，有1970条集中在`HERVH-int`与15种LTR7子型的组合；Dfam条目`DF003440068–DF003440082`，这15种模型均被标注为HERVH的LTR
- 7条来源独有的ERVmap记录也已逐条回查原始RepeatMasker。其中`HERVK30`的527bp全段与`L1PA7`重合，这批记录适合继续保留在坐标和序列待核查表里

---

**添加GENCODE宿主基因关系和CAGE／PolyASite端点证据**：[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FHERV_annotation_step5_20261109.zip?)
- `05_add_gene_and_endpoints.py`读取第四步的`catalogue_v0.2.tsv.gz`、第三步的原始重复块及外部RNA关系、第二步的端点轨道和GENCODE v49主组装GTF

```sh
cd /public/home/GENE_proc/wth/ADnew/reference/HERV_annotation_step5_20261109
sbatch run_step5.sbatch  # /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/work/05_gene_endpoints/
```

- 按实际重复块计算GENCODE基因关系：`context_rules.py`的`load_gencode()`把GTF第4、5列转成0起点、右端不含的区间。`gene`行给出基因整体范围，`exon`行按带版本的`gene_id`归组。同一基因内，合并所有异构体的重叠或相邻外显子，得到该基因的外显子并集。程序同时核对GTF的版本、FAI坐标范围及外显子与所属基因的染色体、方向和边界

  ```py
  start, end = int(left) - 1, int(right)
  ```

  `write_catalogue()`先合并一个hERV单元的实际重复块。`gene_context()`对每个相交基因计算重复块与基因范围的交集，再从这些区间中取出与该基因外显子并集重叠的部分。每个`locus_id–gene_id`组合写一行，附`gene_name`、`gene_type`和链向关系。如果位点和多个基因相交，目录汇总时对各基因的交集再次取并集，避免重叠碱基重复计数

  ```py
  genic_bp = span_bp(merged(spans))
  exon_bp = span_bp(merged(exons))
  context = 'exon_overlap' if exon_bp else 'gene_body_outside_exons' if genic_bp else 'intergenic'
  ```

  | `catalogue_v0.3.tsv.gz`字段          | 含义                                                                                                      |
  | ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
  | `GENCODE_overlapping_genes`          | 有实际块交集的基因数，另分同链、反链和链向未知                                                            |
  | `GENCODE_gene_body_union_bp`         | 重复块与所有相交基因范围的交集并集长度，含外显子部分                                                      |
  | `GENCODE_exon_union_bp`              | 重复块与所有相交基因的外显子并集重叠的去重长度                                                            |
  | `GENCODE_gene_body_outside_exons_bp` | 基因范围交集长度减外显子交集长度                                                                          |
  | `GENCODE_intergenic_repeat_bp`       | 实际重复块总长度减基因范围交集长度                                                                        |
  | `GENCODE_same_strand_exon_union_bp`  | 只对同链基因的外显子交集取并集                                                                            |
  | `GENCODE_context`                    | 有外显子交集记为`exon_overlap`，只有基因体非外显子交集记为`gene_body_outside_exons`，其余记为`intergenic` |

  例如，`HML3_1q32.1b`的实际重复块长5,470bp，其中5,392bp落在一个同链基因范围内。范围内的2,534bp与外显子并集相交，2,858bp位于该基因范围的外显子并集之外，余下78bp在基因范围外。这个结果说明该位点与基因的空间关系。判断RNA的起始来源还需结合单条转录本的端点和剪接结构
- 确定要匹配的RNA端点和参考位置：`add_rna_support()`先从SERVE、TEscape和LongRead_TE_2025筛出外显子与实际重复块相交≥20bp的RNA–位点关系，再读取相关的`transcript_structures.tsv.gz`。程序按转录方向检查第三步保存的5′和3′坐标。`start`和`end`是最外侧外显子的区间边界，因此最后一个碱基坐标为`end - 1`

  ```py
  expected = {'+': (start, end - 1), '-': (end - 1, start), '.': (None, None)}[strand]
  ```

  | 参考证据     | 匹配的RNA端点 | 脚本使用的位置                                                                              |
  | ------------ | ------------- | ------------------------------------------------------------------------------------------- |
  | FANTOM5 CAGE | 5′端          | 第二步从原始BED第7、8列取得的峰顶区间。第五步按相同峰ID核对染色体、链向和峰顶是否在峰区间内 |
  | PolyASite    | 3′端          | 从簇ID解析1起点的代表位置，减1后形成单碱基区间，并核对原始染色体、链向和是否落在该簇内      |

  例如，PolyASite簇`1:16450:-`在代码中使用`[16449,16450)`。FANTOM5的209,911个峰顶中，209,612个宽1bp、298个宽2bp、1个宽3bp，程序保留它们的实际区间。PolyASite的569,005个簇均按其代表碱基匹配
- 分开记录邻近匹配、同块匹配和同LTR块匹配：`AnchorIndex.query()`按染色体和RNA链向检索参考位置。两个轨道的默认窗口都是±50bp，可分别用`--cage-window`和`--polya-window`调整。`Anchor.distance()`计算RNA端点到参考区间中最近碱基的距离。带符号距离沿RNA转录方向计算，正值表示参考位置在下游。

  ```py
  closest = min(max(self.start, pos), self.end - 1)
  return closest - pos if strand == '+' else pos - closest
  ```

  `same_block_evidence()`从窗口候选中再做一次筛选。先找哪些**原始重复块**包含RNA端点，再判断其中是否有同一个块完整包含参考区间。这里使用未合并的重复块，连续的两个块也分别判断

  ```py
  end_blocks = [block for block in blocks if pos is not None and block.start <= pos < block.end]
  for anchor in anchors:
      roles = {block.role for block in end_blocks if block.start <= anchor.start < anchor.end <= block.end}
      if roles:
          matches[anchor] = roles
  ```

  例如，两个原始块分别为`[100,200)`和`[200,250)`，正链RNA 5′端位于199。窗口内最近的峰顶若在`[200,201)`，距离为+1bp，记录在转录本表。若另有峰顶`[195,196)`，距离为−4bp，则它才是这条关系中的最近同块匹配。最近记录按距离绝对值排序，同距离时按参考区间起点、终点和ID排序。共同块中含LTR时，该候选再计入同LTR块

  | 记录层次                | 主要字段及读法                                                                                                                                                                              |
  | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 一个来源的一个RNA转录本 | `transcript_endpoint_support.tsv.gz`中的`CAGE_near_count`、`PolyASite_near_count`是窗口内参考记录数。`*_nearest_*`给出最近参考ID、区间和带符号距离                                          |
  | 一条RNA–位点关系        | `rna_locus_endpoint_links.tsv.gz`中的`*_same_block_count`、`*_same_LTR_block_count`是通过对应块条件的候选数。`*_same_block_nearest_*`给出其中最近的同块记录                                 |
  | 一个hERV目录单元        | `same_direction_*_near_RNA_links`、`same_direction_*_same_block_RNA_links`、`same_direction_*_same_LTR_block_RNA_links`分别统计三种条件下有匹配的同方向RNA关系数。一条关系在每项中最多计1次 |

  匹配参考轨道用的是**RNA与参考轨道同链**。位点汇总另要求**RNA与hERV元件同向**。反向和未知方向的RNA–位点关系保存在明细中。RNA本身链向为`.`时，端点坐标留空。公共来源可共享同一结构或参考位点，关系数按来源和转录本记录计数
- 补充第四步发现的HERVH家族表缺项：`extend_family_tables()`在原始Dfam EMBL中逐条检查`DF003440068`至`DF003440082`。每条需有预期的LTR7亚型名称、`SV 2`，且描述指明是HERVH的long terminal repeat。程序把原表中缺少的`HERVH-int–LTR7亚型`写入`family_model_links_extended.tsv`，再按两侧模型名匹配第四步的配对记录

  例如，`LTR7d2`对应`DF003440078`。第四步有503条`HERVH-int–LTR7d2`关系属于`LTR_model_missing_from_family_table`。第五步的配对表为这些行追加`Dfam_HERVH_LTR7_family_compatible`、accession和版本，原家族分类、配对距离和位点归属仍可在原列中查阅。家族表从647条映射增加到662条。24,035条来源配对中，有1,970条补上了Dfam依据。该依据描述的是模型的家族关系，具体基因组配对还需结合方向、距离及结构证据判读
-  写出v0.3并查看目标位点：`write_catalogue()`逐行核对v0.2中的第三步原始字段，并检查实际重复块的数量、方向、范围及并集长度。在v0.2的列后增加GENCODE和RNA端点字段。

  | 输出文件                                                                                         | 每行或每份的含义                                       |
  | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
  | `catalogue_v0.3.tsv.gz`                                                                          | 一个目录单元，附基因关系汇总和同方向RNA端点关系数      |
  | `unit_gene_links.tsv.gz`                                                                         | 一个位点–基因关系，含基因ID、名称、方向和重叠长度      |
  | `transcript_endpoint_support.tsv.gz`、`rna_locus_endpoint_links.tsv.gz`                          | 一个来源转录本的窗口匹配，或一条RNA–位点关系的同块匹配 |
  | `family_model_links_extended.tsv`、`family_pair_review_v0.3.tsv.gz`、`Dfam_HERVH_LTR7_audit.tsv` | 扩展的家族映射、加证据后的来源配对和Dfam逐模型核对表   |
  | `step5_summary.json`、`step5_summary.tsv`、`target_loci_context.tsv`、`context_bundle.zip`       | 参考版本和数量校验、7个目标位点及汇总回传包            |

  服务器结果有670,669个目录单元、504,543条位点–基因关系和1,008,646条满足≥20bp的RNA–位点关系。有外显子重叠的单元43,357个，仅有基因体非外显子重叠的单元377,909个，基因间单元249,403个。下表统计至少有一条符合条件的同方向RNA关系的目录单元数

  | 轨道      | ±50bp内有匹配 |  同块 | 同LTR块 |
  | --------- | ------------: | ----: | ------: |
  | CAGE      |        21,146 |   853 |     762 |
  | PolyASite |        18,120 | 3,514 |   2,968 |

  `target_loci_context.tsv`中，`HML3_1q32.1b`有20条CAGE邻近关系、0条CAGE同块关系，以及18条PolyASite同LTR块关系。用同批公共数据复算明细，18条关系均指向正链`chr1:205896087`这个PolyASite代表碱基（GRCh38，1起点），位于该单元的3′端`MER9A2`块内。这些记录支持同一个3′终止区域。`MER61_21q21.1a`的2,088bp实际重复块全部与同链基因的外显子并集相交，后续区分转录来源时可对照跨重复块边界的长读长剪接连接

[结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fstep5_res.zip?)
- 用正式的GRCh38主组装和GENCODE v49生成了v0.3：共有670,669个条目、728,316个重复块和504,543条位点–基因关系，15个Dfam模型为1,970条原始配对补齐了家族依据
- 7个目标位点各与1个同链GENCODE基因重叠

  | 位点                |         同链外显子覆盖 | CAGE邻近／同块 | PolyASite邻近／同块 |
  | ------------------- | ---------------------: | -------------: | ------------------: |
  | `HARLEQUIN_6p21.31` |        0/5,569bp（0%） |           0／0 |                0／0 |
  | `HERVW_15q21.2`     |    284/3,136bp（9.1%） |           0／0 |                0／0 |
  | `MER41_13q13.3`     |    290/5,418bp（5.4%） |           1／0 |                0／0 |
  | `HML1_1q32.1`       | 1,826/5,007bp（36.5%） |          19／0 |               12／0 |
  | `HML3_1q32.1b`      | 2,534/5,470bp（46.3%） |          20／0 |              18／18 |
  | `MER61_21q21.1a`    |  2,088/2,088bp（100%） |           5／0 |                0／0 |
  | `MER61_21q21.1b`    |   800/3,143bp（25.5%） |           7／0 |                0／0 |

  覆盖比例以实际重复块的总长度为分母，端点列统计同方向RNA–位点关系
- `HML3_1q32.1b`有明确的3′端候选：用同一批公共数据重建明细后，18条同块关系均匹配到3′端`MER9A2`块内的同一个PolyASite代表位点`chr1:205896087`（GRCh38，1起点，正链），它们提供的是对同一个候选终止区域的支持；7个位点的同块CAGE计数均为0，转录起点仍需结合长读长的5′端和剪接链判断
- `MER61_21q21.1a`的重复块全部被同链基因的外显子并集覆盖。这个位点单凭reads覆盖难以区分宿主转录和hERV自身转录，接入长读长后可以重点看跨越重复块边界的剪接连接

最终的注释文件[catalogue_v0.3.xlsx](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fcatalogue_v0.3.xlsx?)（`work/05_gene_endpoints/catalogue_v0.3.tsv.gz`解压后转成的xlsx格式）
- A–O：位点、分类和重复块
  
  | Excel列 | 字段                        | 含义和用途                                                                                                                      |
  | ------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
  | A       | `locus_id`                  | 项目内的位点主键。Telescope沿用原ID，新增候选使用`HC_`开头的ID。后续计数矩阵和证据表都用它对应。                                |
  | B       | `chrom`                     | GRCh38主组装中的染色体或scaffold名称，与比对参考一致。                                                                          |
  | C–D     | `start0`、`end0`            | 位点**外层跨度**的起点和终点，采用0起点、左闭右开。用于定位、浏览和初筛。                                                       |
  | E       | `strand`                    | 重复元件在参考基因组中的方向。RNA与元件的同向、反向关系以此为基准。                                                             |
  | F       | `kind`                      | 条目来源类型。`Telescope_baseline`为旧位点，`additional_repeat_unit_candidate`为新增候选。                                      |
  | G       | `telescope_id`              | 原Telescope ID，便于和毕设结果及使用Telescope的文献对照。新增候选留空。                                                         |
  | H       | `source_structure_category` | Telescope原始结构标签。例如`prototype`对应两侧LTR与internal的结构，`oneside`对应单侧LTR，`internal`对应内部区域。新增候选留空。 |
  | I       | `canonical_models`          | 归一化后的重复模型名，可同时包含internal与LTR模型。例如`hervk9-int;mer9a2`。用于核对组成及家族配对。                            |
  | J       | `repeat_families`           | 组成块的来源家族标签，例如`ERVK`、`ERV1`、`ERVL-MaLR`。                                                                         |
  | K       | `scope`                     | 项目分析范围。`core_ERV`为ERV1、ERVK、ERVL，`related_MaLR`为MaLR，`other_LTR`为Gypsy等其他LTR，`unclassified_LTR`为分类待定。   |
  | L       | `block_union_bp`            | 实际重复块取并集后的长度。重叠碱基只计一次，也是计算位点覆盖比例的分母。                                                        |
  | M       | `blocks`                    | 原始重复块的数量。每块坐标和`LTR`、`internal`等角色在`locus_blocks.tsv.gz`中。                                                  |
  | N       | `span_gap_bp`               | 外层跨度内未被重复块覆盖的长度，等于`end0 − start0 − block_union_bp`。                                                          |
  | O       | `readiness`                 | 初始目录状态。`existing_baseline`表示旧位点，`candidate_review_required`表示新增候选需要复核。                                  |

  - 一个hERV位点从最左边重复块的起点`start0`到最右边重复块的终点`end0`的整个基因组区间
  
  例如，`HARLEQUIN_6p21.31`的外层跨度是5,947bp，7个重复块的并集是5,569bp，中间有378bp空档。导出计数区域时要取这7个块的实际坐标（相当于Telescope中一个位点下面有多条`exon`记录）
- P–V：结构复核和计数归属

  | Excel列 | 字段                       | 含义和用途                                                                                                                       |
  | ------- | -------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
  | P       | `exact_equivalence_group`  | 完全等价的注释组ID。要求染色体、方向、外层边界，以及按模型和角色分组的块区间均一致。本版整列为空。                               |
  | Q       | `proposed_representative`  | 建议代表ID。有等价组时优先选Telescope ID，本版各行均指向自身。                                                                   |
  | R       | `identity_review`          | 是否发现与其他条目的实际重复块重叠。本版25,638条记录标为`block_overlap_requires_review`。                                        |
  | S       | `structure_review`         | 结构复核状态，区分沿用Telescope结构、来源结构标签待复核、新增候选结构待解析。                                                    |
  | T       | `overlap_assessments_json` | 按类别记录该条目涉及的重叠关系数，例如异模型重叠、反向重叠、同模型局部重叠。对应位点和交集长度要查`unit_overlap_review.tsv.gz`。 |
  | U       | `source_review_flags_json` | 按类别记录来源标记数，例如HERVarium的solo标签冲突、LTR–internal配对待查、同一来源LTR关联多个internal。                           |
  | V       | `count_reference_action`   | 试计数的处理建议，包括保留为Telescope对照、保留新增候选供试计数、先复核重叠再决定计数归属。                                      |

  - 例如，`MER41_13q13.3`在R列没有检测到目录单元间的块冲突，U列却有一项`source_solo_label_review`。这是因为HERVarium把一个`MER41B`片段标作solo，而Telescope将重叠区段标为已有位点的组成块
- W–AH：外部RNA与位点的关系
  
  以RNA转录本–位点关系为统计单位。第三步用RNA的实际外显子与重复块相交，同一关系的交集去重后达到20bp才计入。`same`、`opposite`、`unknown`分别表示RNA相对元件同向、反向、方向无法确定

  | RNA来源        | 同向                                  | 反向                                      | 方向未知                                 |
  | -------------- | ------------------------------------- | ----------------------------------------- | ---------------------------------------- |
  | SERVE          | W `SERVE_same_ge20_links`             | X `SERVE_opposite_ge20_links`             | Y `SERVE_unknown_ge20_links`             |
  | TEscape        | Z `TEscape_same_ge20_links`           | AA `TEscape_opposite_ge20_links`          | AB `TEscape_unknown_ge20_links`          |
  | 公共长读长目录 | AC `LongRead_TE_2025_same_ge20_links` | AD `LongRead_TE_2025_opposite_ge20_links` | AE `LongRead_TE_2025_unknown_ge20_links` |

  | Excel列 | 字段                                     | 含义和用途                                                                                                  |
  | ------- | ---------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
  | AF      | `SERVE_brain_same_ge20_links`            | W列中组织被标为脑组织的子集，可优先查看与研究组织相关的公共RNA结构。                                        |
  | AG      | `all_ge20_links`                         | W–AE九列之和，包括全部来源和方向。                                                                          |
  | AH      | `observed_5prime_in_LTR_same_ge20_links` | 三个来源中，RNA与元件同向、外显子交集≥20bp，而且观察到的RNA 5′端落在LTR块内的关系数。用于筛查候选起始位置。 |

  一个RNA可以覆盖多个位点，相同结构也可能在多个公共目录中出现
- AI–AR：GENCODE v49宿主基因关系

  均按实际重复块计算。对一个基因，先把所有注释转录本的外显子取并集。汇总到位点时，再对跨基因的交集取并集

  | Excel列 | 字段                                                                                         | 含义和用途                                                                                                            |
  | ------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
  | AI      | `GENCODE_context`                                                                            | 有任一外显子交集则为`exon_overlap`。只有基因范围交集则为`gene_body_outside_exons`。没有基因范围交集则为`intergenic`。 |
  | AJ      | `GENCODE_overlapping_genes`                                                                  | 基因范围与该位点重复块有交集的基因数，按`gene_id`计。                                                                 |
  | AK–AM   | `GENCODE_same_strand_genes`、`GENCODE_opposite_strand_genes`、`GENCODE_unknown_strand_genes` | 将AJ按同链、反链、方向未知拆分。                                                                                      |
  | AN      | `GENCODE_gene_body_union_bp`                                                                 | 重复块落在任意GENCODE基因范围内的碱基数。                                                                             |
  | AO      | `GENCODE_exon_union_bp`                                                                      | 重复块与任意GENCODE外显子并集相交的碱基数，包括不同链。                                                               |
  | AP      | `GENCODE_gene_body_outside_exons_bp`                                                         | 重复块位于基因范围内、外显子并集外的碱基数，等于AN减AO。                                                              |
  | AQ      | `GENCODE_intergenic_repeat_bp`                                                               | 重复块落在所有已注释基因范围之外的碱基数，等于L减AN。                                                                 |
  | AR      | `GENCODE_same_strand_exon_union_bp`                                                          | 只考虑同链基因时，与其外显子并集相交的碱基数。`AR / L`可用来筛查宿主外显子重叠程度。                                  |

  例如，`MER61_21q21.1a`的AR和L都是2,088bp，说明其重复块全部被同链基因的外显子并集覆盖。分析这个位点时，可以用长读长检查RNA从哪里起始、怎样连接到重复块，以及是否存在可区分转录来源的剪接连接
- AS–AX：CAGE和PolyASite端点证据
  
  这6列先限定RNA与hERV同向且外显子交集≥20bp，再在同RNA链、端点±50bp内找公共证据。CAGE匹配RNA的5′端和FANTOM5峰顶，PolyASite匹配RNA的3′端和簇的代表碱基

  | 证据      | 邻近匹配                                     | 同块匹配                                           | 同LTR块匹配                                            |
  | --------- | -------------------------------------------- | -------------------------------------------------- | ------------------------------------------------------ |
  | CAGE      | AS `same_direction_CAGE_near_RNA_links`      | AT `same_direction_CAGE_same_block_RNA_links`      | AU `same_direction_CAGE_same_LTR_block_RNA_links`      |
  | PolyASite | AV `same_direction_PolyASite_near_RNA_links` | AW `same_direction_PolyASite_same_block_RNA_links` | AX `same_direction_PolyASite_same_LTR_block_RNA_links` |

  near只要求窗口内有匹配。`same_block`要求RNA端点和整个参考锚点落在同一个原始重复块内。`same_LTR_block`还要求该块是LTR。三者是嵌套计数，每条RNA–位点关系在每项里最多计一次

  例如，`HML3_1q32.1b`有20条CAGE邻近关系、0条CAGE同块关系。它的18条PolyASite同LTR块关系则都指向3′端`MER9A2`块中的同一个代表位点`chr1:205896087`。所以后续要查的是这个候选3′端是否在本项目样本中复现

---

**准备位点试计数GTF**：[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FHERV_counting_pilot_20261111.zip?)
- 读取`catalogue_v0.3.tsv.gz`和第三步的重复块、RepeatMasker片段及HERVarium对应表。`select_catalogue()`保留Telescope原位点，并为扩展版筛选`core_ERV`候选。新增候选的组成块须均为LTR，有同链、同模型、双向覆盖≥80%的唯一HERVarium solo对应，且通过结构和重复块冲突检查
- 导出时先合并同一ID内重叠或相邻的实际重复块，再用`partition_blocks()`找出同链多个ID共享的区间。共享区间从各自的计数范围扣除，记录在`excluded_regions.tsv.gz`。`write_reference()`将`[start0, end0)`转换成GTF的`[start0 + 1, end0]`，同一位点的多行共用一个`locus` ID。对相隔1bp的同ID区间，脚本从右侧区间起点额外扣去1bp，防止Stellarscope 1.5读入时合并这两段

```sh
cd /public/home/GENE_proc/wth/ADnew/reference/HERV_counting_pilot_20261111
sbatch run_step6.sbatch  # /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/work/06_counting_pilot
```

[结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Fcount_res.zip?)

| 试计数GTF            | 可计数ID |  区间数 |
| -------------------- | -------: | ------: |
| Telescope基线        |   14,267 |  42,175 |
| 全量RepeatMasker LTR |  728,184 | 728,187 |
| 项目扩展版           |  155,429 | 187,468 |

##### try1复核与流程

主要流程：
- 用Telescope作为基础，保留14000多个Telescope位点的ID、边界和方向，同时记录其中的LTR/internal位点，又计算每个位点中各重复块（也就是telescope注释表gene中的多个exon）的长度以及它们的间隔
- 判断哪些RepeatMasker片段已经由Telescope覆盖：对每条片段，查找同染色体、同方向、同规范模型的Telescope块，相交区间达到80%就把这条RepeatMasker片段归到这个Telescope位点
  - 例如，Telescope块是`[100,200)`，RepeatMasker片段是`[90,200)`，则覆盖率是`100/110=90.9%`。这条片段可以归到该位点，位点和组成块继续使用Telescope坐标，不会因为这个匹配把位点扩到90
- 将rmsk中672,419条剩余片段按染色体、方向、模型、基因组位置整理（把可能属于同一次插入、但被分段注释的片段放到同一个候选里），命名为`HC_…`。如果有片段在基因组间隔为0–100bp、模型起止坐标沿链方向推进、模型端点差在−20到100时就把两个片段归到同一个候选位点。最后得到640,710个单块、15,692个多块
  - 模型端点差：按模型坐标递增的顺序，用后一段的模型起点减前一段的模型终点
  - 例如`HC_04d5604b710115c2d546`：两段正链`MLT1K`在基因组上相距11bp，分别命中模型的`1–93`和`148–301`，两端都向前推进，模型端点差是`148−93=55`，于是进入同一个候选，存储时是一个位点+两个块的形式
- 将ERVmap、HERVarium和HERVd中的条目与上述片段比对，用方向、模型和覆盖比例区分对应候选、普通重叠、反向和模型分歧。只有当同向、两者的模型集合有共同模型、它们在对方的覆盖比例均≥80%时才认为是同一片段
  - 模型集合：这里比较的是一条来源记录和一个目录位点，一个位点可能包含多个重复块，每个重复块对应的模型可能不同，所以一个位点可能包含多个模型
- 挂接转录证据：把外显子与各位点的实际重复块相交，每个转录本–位点组合记录交集bp、交集占RNA外显子的比例、交集占位点重复块的比例，判断RNA覆盖了多少重复序列、覆盖发生在哪一链，以及5′端是否落在重复块内

后处理：
- 计算外层（位点）重叠后，再计算位点里各重复块的重叠，排查哪些可能是同一注释的重复表示，哪些是各自独立、但局部重叠的位点
- 与gencode注释整合：	把实际重复块分别与基因范围、该基因所有转录本的外显子并集相交，判断信号是否可能与已注释的宿主外显子混在一起，比如有的位点在基因内部但不是在外显子区域，有些与linc基因的外显子重叠
- 补充Dfam家族依据：主要是模型名和hERV家族的关系（比如LTR7对应HERVH）
- 生成计数gtf：保留全部的telescope，另外选入141,162个候选，所有组成块均为LTR，有同链同模型、双向覆盖≥80%的唯一HERVarium solo对应。也是telescope的那种一个位点名包含多个exon（重复块）的形式，不过是把telescope的exon按前述规则合并后的

一些问题：
- 合并重复块的合理性：
  - 如果是在同一个位点中，比如telescope中某个位点包含了5个重复块，中间有一些较短的间隔，比如`[1, 10], [11, 20], [18, 25], [27, 40], [150, 160]`，我们现在给合并成`[1, 25], [27, 40], [150, 160]`，如果有的读段正好匹配到`[1, 25]`，在合并后的版本中，重叠碱基数就是25，而原先是10+10+8=28，但考虑到telescope还会在比对时还会对重复块间的重叠进一步去重，所以实际上是没有影响的
  - 如果本来在rmsk中就是两行记录，我们合并后会把它们写上同一个id，相当于把原rmsk的几个不同位点的计数合并了
- dfam补充信息中是不是可以获取到LTR模型名和hERV家族的对应关系？这样也许可以把最终位点的命名统一一下

##### try2

感觉总体流程还是有些过于复杂了。我有一个自己的想法：
- 能否用HERVarium+telescope作为基础，rmsk作为验证，dfam补充信息（这里面是不是可以获取到LTR模型名和hERV家族的对应关系？我的主要出发点就是“假设telescope的注释已提供了以internal为核心的hERV注释，那么我们是否只补上solo lTR的部分，并把solo LTR和HERV家族作对应即可”，因为我们最后想得到的注释表肯定要是一个比较精简的，不要求特别全面但应保证每个序列都是准确且与hERV相关的
- 可以把最终位点的命名统一一下，现在的HC开头加一堆乱码的格式完全没有标识性
- telescope也是基于rmsk的，我们想避免“telescope/HERVarium作者过滤rmsk时删除了某条序列，但我们现在又给它加回来的情况”
- 一个很重要很需要谨慎的点就是合并重复块的合理性，这块很难进行一个评估，所以尽量少进行合并和连接的操作，多使用现有的注释

**HERVarium怎么判定solo LTR**：
- HERVarium在GRCh38上用RepeatMasker 4.1.8和Dfam 3.9提取`LTR/ERV`类的LTR片段
- 把同染色体、同链、同模型且相隔不超过100bp的片段合成一个区间
- 随后从每个internal区间出发，在同链、同ERV大类的两侧各找200bp内最近的LTR
- 没有被任何internal选中的LTR就标为`solo`
- 也参考了Telescope的合并规则，不过正式结果采用自己的200bp合并规则
- gpt说需要再查一次附近的internal，项目文件里就有一个例子：chr1上的一条`LTR8`被标为`solo`，同链、同家族的`HUERS-P1-int`却在51bp外，该internal选中了离它只有8bp的`LTR39`。说明HERVarium可能把某些前病毒残片标成solo

| `role`   | 含义                                                                  |  位点数 |
| -------- | --------------------------------------------------------------------- | ------: |
| `solo`   | 没有被任何internal选为侧翼LTR                                         | 537,911 |
| `5prime` | 被选为internal转录方向上的5′侧翼LTR                                   |  10,447 |
| `3prime` | 被选为internal转录方向上的3′侧翼LTR                                   |  11,071 |
| `both`   | 同一条LTR既被选为一段internal的5′侧翼，也被选为另一段internal的3′侧翼 |   1,165 |

**HERVarium和telescope构建hERV internal的方式有什么不同**：
- 在从rmsk中获取hERV相关片段的方式上来看：
  - Telescope以一个internal为中心，从指定模型出发
    - 先规定哪些模型可以配在一起：`families.tsv`每行给一个HERV家族、一个internal模型和一组可配对的LTR模型。例如，`HML2`的internal模型是`HERVK-int`，对应的LTR模型包括`LTR5`、`LTR5A`、`LTR5B`和`LTR5_Hs`，之后构建程序按家族从UCSC提取这些模型的RepeatMasker记录
  - HERVarium先分别构建internal和LTR区间，再给它们建立关联
    - 在GRCh38上用RepeatMasker 4.1.8和Dfam 3.9重新建立rmsk总索引表，按`-int`等模型名标记提取internal片段；LTR片段独立生成，再从每条internal的5′和3′侧各找200bp内最近的同链、同ERV大类LTR
- 在对internal片段的后处理方式上：
  - Telescope：先用10bp阈值聚合很近的同链片段，再用2,500bp阈值检查较远的片段，并要求它们在重复模型上的命中位置能够接续。例如，两个片段分别命中同一模型的前段和后段，中间即使隔着一段插入，也可能属于同一个internal
  - HERVarium：同染色体、同链、同模型的片段有重叠或间隔≤200bp时，合并成一个连续区间

造成的影响：
- 会有“多条HERVarium记录共同对应一个Telescope位点”或“多个Telescope位点对应一个HERVarium记录”的情况
  - Telescope合，HERVarium拆：`HERVW_1p33a`，两组`HERV17-int`片段间隔约300bp，在模型上的命中位置可以接续；Telescope给它们同一个位点ID，HERVarium按200bp规则保留两条记录。所以逐条比较时，HERVarium的任一条都只覆盖Telescope位点的一部分
  - HERVarium合，Telescope拆：`MER41_4q13.1b`和`MER41_4q13.1c`，两条负链`MER41-int`相隔67bp。HERVarium把它们合成一条连续记录；Telescope进入第二轮时要求在重复模型上的命中位置能接续，它不符合这个要求，所以分成两个位点
- 整个hERV位点的起止坐标也受到侧翼归属的影响：比如chr5的`ERVL_5q22.2`，两边的internal完全相同，Telescope纳入了相隔215bp的`MLT2B1`，所以整个位点的左端比internal左端多伸出594bp（379bp的LTR＋215bp的间隔）；HERVarium的配对窗口是200bp，这条LTR在它的表里标为`solo`
- 即使两边各只有一条internal，外侧端点也可以不同：比如`ERVLE_1p35.2f`，两边都是chr1负链的`ERVL-E-int`。统一到0起点、左闭右开坐标后，Telescope是`[31994775, 31995333)`，HERVarium是`[31994775, 31995402)`，右端差了69bp；rmsk在这里有一条同模型命中，坐标与Telescope一致
- 即使坐标完全相同也可以有模型分歧：比如chr1负链的`[218749208, 218755012)`，两边的internal覆盖范围完全相同，rmsk把这里的两条命中都标为`HERVE_a-int`；Telescope沿用这个模型，位点叫`HERVEA_1q41`；HERVarium给出的模型是`HERVE-int`，如果按按Telescope的`families.tsv`，这两个模型分别归到`HERVEA`和`HERVE`

回到最开始的问题：为什么有的internal只在一张表里出现
- 模型未进入Telescope的收录清单：比如HERVarium在chr4的`[175330799, 175334624)`收录了`HERV16-int`，项目的UCSC rmsk在这一区域也有多条`HERV16-int`命中，但Telescope的`families.tsv`没有列这个internal模型，因此它不会以`HERV16-int`进入Telescope的位点构建
- 两边都收录该模型，但该位置的命中太短：比如HERVarium在chr1的`[21048848, 21049112)`收录了一条`ERVL-E-int`，但这条命中只覆盖模型的约264÷5,667＝4.7%，附近也没有可在2,500bp内接续的同模型片段，把这条记录作为独立internal应用Telescope的10%门槛，就会被滤掉
- Telescope有些模型在HERVarium发布的internal表里没有记录：例如`ERV316A3_1p35.3b`对应的`ERV3-16A3_I-int`在项目的UCSC rmsk中有同坐标命中，但HERVarium的internal发布表没有这个模型的记录
  - 值得注意的是，Telescope中找不到HERVarium同链internal交集的1,506个位点里，**1,434个（95.2%）**集中在`ERV3-16A3_I-int`和`HERV4_I-int`两个模型

    例如`ERV316A3_Xq22.1c`在Telescope和UCSC rmsk里都叫`ERV3-16A3_I-int`，HERVarium在完全相同的坐标和链上标成了`HERV16-int`，两者对应不同的Dfam登录号

**两套的internal实际有多一致**：

| 每条记录的最佳匹配             | HERVarium internal | Telescope位点 |
| ------------------------------ | -----------------: | ------------: |
| 同模型，覆盖区间完全一致       |              2,092 |         2,092 |
| 同模型，有重叠，覆盖区间不同   |             15,322 |         8,466 |
| 有同链重叠，命中的都是其他模型 |              4,711 |         2,139 |
| 无同链internal重叠             |             26,730 |         1,506 |
| **合计**                       |         **48,855** |    **14,203** |

- 一个位点对应多条记录：例如，Telescope的`HERVW_1p33a`把附近的`HERV17-int`片段归在一个位点下，GTF保留了各个片段。HERVarium在这里给了两条`HERV17-int`，中间相隔304bp，超过其200bp合并阈值
- 区间完全相同、模型名不同：例如chr1负链的`[218749208,218755012)`，HERVarium标为`HERVE-int`，Telescope标为`HERVE_a-int`，两者在`families.tsv`里分别对应`HERVE`和`HERVEA`

---

```sh
module load miniconda3/base
conda activate herv-annotation
cd /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/try2-1
python ./merge_herv_annotations.py \
  /public/home/GENE_proc/wth/ADnew/reference/herv_annotation \
  ./herv_merge_step1
```

思路1：[代码](https://lwstkhyl.me/api/download/?files=%22A_new_start%2Fscript%2Ftry2-1%22) \| [结果](https://lwstkhyl.me/api/download/?files=%22A_new_start%2Fres%2Ftry2-1%22)
- 保留Telescope原始位点，从HERVarium补充solo LTR，新增范围限chr1–22、chrX、chrY上的ERV1、ERVK和ERVL（用Telescope的`families.tsv`查家族，能唯一对应的才进入下一步，家族不明确的留在复核表）
- 区分重复、重叠和近邻：与Telescope已有LTR的染色体、坐标、链和模型都一致时，主表只保留Telescope记录。其他与Telescope跨度重叠的候选，以及其余新增LTR之间的重叠，暂存复核
  - 200bp内有同链、同家族internal时，只记录近邻ID和距离，候选照常进入合并表（例如前面提到的`LTR8`实际保留了，距离标记为51bp）

  ```
  Telescope位点: 14,968
  纳入的solo LTR: 81,719
  其中有附近同家族internal: 23
  暂未纳入的solo LTR: 156,460
    unmapped_family: 125,867
    ambiguous_family: 27,086
    telescope_span_overlap: 1,620
    duplicate_telescope_ltr: 1,418
    near_same_family_internal: 1,120
    telescope_block_overlap: 1,039
    solo_overlap: 605
  ```

- 与rmsk进行核对

  | 核对结果                                 | 位点数 |
  | ---------------------------------------- | -----: |
  | 坐标、链、模型、ERV大类完全一致          | 91,396 |
  | 同链、同模型、同大类，全部覆盖但边界不同 | 15,561 |
  | 同链、同模型、同大类，部分覆盖           | 25,310 |
  | 同链、同模型，但ERV大类字段不同          |  2,685 |
  | 同链命中其他`repClass=LTR`的模型         | 15,316 |
  | 仅在反链命中`repClass=LTR`               |    170 |
  | 仅命中非LTR重复序列                      |    895 |
  | 无`rmsk`重叠记录                         |  5,127 |

---

```sh
module load miniconda3/base
conda activate herv-annotation
cd /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/try2-2
python merge_herv_internal_solo.py \
  /public/home/GENE_proc/wth/ADnew/reference/herv_annotation \
  ./herv_internal_solo_local
```

思路2：[代码](https://lwstkhyl.me/api/download/?files=%22A_new_start%2Fscript%2Ftry2-2%22) \| [结果](https://lwstkhyl.me/api/download/?files=%22A_new_start%2Fres%2Ftry2-2%22)
- 之前说把hERV家族限制在ERV1、ERVK和ERVL，但HERVarium还给了第四类`ERVL-MaLR`的位点，之前做毕设的时候找rmsk，我记述的是“MaLR是哺乳动物LTR逆转座子，ERVL-MaLR是和ERVL谱系关系很近的一类MaLR元素”，用gpt重新找了一下，给出的描述如下
  
  按广义的演化分类，可以算作人类**Class III（ERV3）**相关的内源性逆转录元件；具体到分支，称为**MaLR**更准确。专门研究MaLR演化的论文把它列为ERV3的一个分支，一些综述也指出，有些分类把MaLR纳入Class III，依据是部分MaLR与这一类ERV有`gag`序列同源性。经典ERV分类常用`pol`来判断亲缘关系，而MaLR缺少可辨认的`pol`同源序列，所以对它的具体祖源要保留一定余地

  所以可以说gpt也不太能确定这玩意算作hERV，属于是算了也行不算也行的概念？但一个重要的因素是HERVarium有298,389条MaLR solo LTR候选，超过其余三大类合计的238,179条，实在是太多了，因此也许对于现在的情况只保留三大类比较合理
- 一个问题：是否要把它们对internal的注释先统一一下？

```sh
module load miniconda3/base
conda activate herv-annotation
cd /public/home/GENE_proc/wth/ADnew/reference/herv_annotation/try2-2/herv_try2_code/
python3 build_herv_gtf.py /public/home/GENE_proc/wth/ADnew/reference/herv_annotation ./results
```

在进入流程说明前先说一些我们规定的处理方式和定义：
- 在telescope和HERVarium记录中，每个位点/片段都会有一个对应的重复序列模型（或者说类别）。我们定义“**模型名相同**”：如果两个记录中模型名相同就直接算成相同；当原名不同时，如果两个名字各自唯一指向同一个Dfam登录号，也算作模型名相同
  
  dfam中的记录是这样的：

  ```
  NM   LTR2
  AC   DF000000449;
  DR   Repbase; HARLEQUINLTR.
  ```
  
  `NM`是Dfam记录的模型名，`AC`是登录号，`DR`列出了这条记录对应的Repbase名称

  `LTR2`和`HARLEQUINLTR`在这份文件中都唯一指向`DF000000449`，我们把它们视作同一模型名
- **双向覆盖率**：用同一段重叠的碱基数，分别除以两条记录各自的长度
  
  例如，HERVarium候选长100bp，`rmsk`命中长80bp，且这80bp全部落在候选内，于是它们的交集长度就是80bp

  | 看哪条记录被覆盖 | 计算   | 覆盖率 |
  | ---------------- | ------ | -----: |
  | HERVarium候选    | 80÷100 |    80% |
  | `rmsk`命中       | 80÷80  |   100% |

  这两个比例都≥80%，我们就说它通过双向覆盖率筛选

  如果100bp的候选完整落在一条500bp的命中里，两个比例就是100%和20%，只达到了一侧的门槛

  跟Telescope对照时，Telescope一侧用实际internal exon合起来的长度，片段之间的空档不算进去
- **模型总长**：用Telescope原始`transcripts.gtf`的internal exon计算，第7列给出链方向，第9列属性里的`repEnd`是命中在重复模型上的终点，模型总长等于`repEnd`加上模型末尾尚未命中的碱基数

  | GTF链方向 | 末尾剩余碱基数 | 模型总长公式        | `ERVL-E-int`实例        |
  | --------- | -------------- | ------------------- | ----------------------- |
  | 正链`+`   | `−repLeft`     | `repEnd − repLeft`  | 1,181−(−4,486)＝5,667bp |
  | 负链`-`   | `−repStart`    | `repEnd − repStart` | 5,341−(−326)＝5,667bp   |

  Telescope缺少该模型的长度时，用UCSC rmsk的同名字段按相同公式推算
- **模型覆盖率**：用入选的`rmsk`证据在重复模型上覆盖的bp除以模型总长，精确单条和近似单条都用命中的rmsk条目的模型起止坐标（不把HERVarium候选和rmsk取交集），多段重建则把各段的模型区间取并集 且重复覆盖的模型碱基只计一次
  - 注：有极少数的行这里的几个值会有冲突，这类的行会删去不参与统计
  - 原因：Telescope原流程使用了`模型覆盖率≥10%`的筛选条件，所以我们也仿照一下
  - 例1：HERVarium候选和近似单条命中各长100bp，在基因组上重叠80bp，双向覆盖率均为80%。如果这条命中的模型坐标是`401–500`，模型总长为1,000bp，那么模型覆盖率是`100÷1,000＝10%`
  - 例2：假设一条HERVarium internal候选由3段同模型的`rmsk`命中重建，模型总长为1,000bp：（以下都是模型上的坐标）
    - 前两段覆盖`[881,940]`和`[921,970]`。重叠的`[921,940]`有20bp，只计一次。取并集后得到`[881,970]`，共90bp
    - 第三段假设覆盖`[981,1020]`。模型到第1,000位结束，所以只计`[981,1000]`的20bp。`[971,980]`是段间空档，也不计入
    - 因此，这条候选覆盖了模型上的110个碱基，模型覆盖率为`(90+20)/1000=11%`

- **重叠**：一个HERVarium记录与Telescope `exon`同染色体、同链且基因组坐标有重合；多个片段计算长度或重叠bp时取区间并集（重复覆盖的碱基只计一次）
- **`rmsk`证据/检验**：对每条HERVarium候选，查找与它同染色体、同链、同模型且基因组坐标重叠的`rmsk`记录；候选已有ERV大类时，再要求大类相同
  - **单条精确命中**`exact_single`：有一行`rmsk`记录的起点和终点都与候选一致
  - **近似单条命中**`reciprocal_single`：有一行`rmsk`记录且起点/终点不一致，双向覆盖率≥80%
  - **多条命中**`reconstructed`：有2行rmsk记录满足“两端完全对齐”（最左片段的左端等于HERVarium候选的起点，最右片段的右端等于候选的终点）、“相邻片段的基因组间隔为0–200bp”、“沿元件方向，模型坐标依次向前”（命中的模型起点和终点都要逐段增大，且命中模型总长相同）
  
    注：如果同一候选既满足多条命中，又满足单条命中，则最后会标记为单条命中（精确/近似），这涉及到后面的rmsk证据优先级判断
  - 记录表中的标记：
    - `no_model_strand_hit`：找不到与候选坐标重叠、且同染色体、同链、同模型、同ERV大类的`rmsk`记录
    - `insufficient_boundary_agreement`：只找到一条命中，起止坐标未完全一致，且至少一个方向的覆盖率低于80%
    - `multi_boundary_disagreement`：找到多条命中，但候选至少有一端找不到可对齐的片段
    - `multi_overlap_or_gap`：两端都有可对齐的片段，但找不到一组互不重叠、相邻间隔均在0–200bp的片段把两端接起来
    - `multi_model_order_disagreement`：有片段组合满足基因组上的边界和间隔要求，但找不到一组同时满足模型起点和终点逐段递增、模型总长一致的片段
- **大类**：共有四种ERV1、ERVK、ERVL和ERVL-MaLR，在判重时都一起算，最后结果中按大类分出只包括ERV1、ERVK、ERVL三种的主表和还包括ERVL-MaLR的
  - telescope和HERVarium的LTR表记录了大类信息，我们直接沿用
  - HERVarium的internal表没有这个信息，我们在对它进行rmsk检验后，把匹配到的rmsk位点的大类信息作为internal的大类信息
- 最后写入gtf的都来自Telescope的原始exon或HERVarium的原发布区间，不会和rmsk取交集

**先对internal进行处理**：把48,855条HERVarium internal先和同链的Telescope的internal `exon`比较，看哪些HERVarium internal能对应到已有telescope注释，哪些需要新增
- **一个Telescope位点对应一条HERVarium internal**（在只碰到这个Telescope位点的HERVarium记录中，只有一条满足同模型、自身至少80%被覆盖，这一条也覆盖了该Telescope位点至少80%的internal）：关联到原位点（5,636 `linked_single`）
- **一个Telescope位点对应多条HERVarium internal**（HERVarium的A、B两条记录分别覆盖了Telescope位点X的不同片段，A只碰到X B也只碰到X 且与X同模型、自身至少80%被覆盖，把它们覆盖到的internal碱基合在一起，达到X的internal总长度的80%）：关联到原位点（3,265个Telescope位点 8,879个HERVarium记录 `linked_multiple_hervarium`）
- **一条HERVarium记录跨多个Telescope位点**：对每个位点分别检查是否同模型，以及HERVarium记录和Telescope internal是否各自至少80%被覆盖
  - 恰好一个位点达标（一条HERVarium internal同时与位点X、Y重叠，X与它同模型 且两边各有90%的碱基相互重叠，Y只覆盖了这条HERVarium记录的5% 不达标）：关联到原位点（115 `multiple_telescope_unique_match`）
  - 其它：不关联（365 `multiple_telescope_unassigned`）
- **只在HERVarium找到的internal**（没有碰到任何同链Telescope internal exon）：26,730条进入`rmsk`核验，判断是否需要新增
  - 26,730条中有14,208条获得合格**`rmsk`证据**
  - **碰到Telescope同链`exon`**的5条排除（`overlap_telescope_exon`）：前面只看了属性为internal的exon，这里也包括属性为LTR的exon
  - 若候选完整落在同链位点的空档内，且与该位点同大类、同模型，则查两侧最近的`exon`：两侧须都是同模型internal、模型总长一致，候选的模型坐标能接在两段之间且互不相交，且只能匹配到一个Telescope位点上。我们没找到满足该条件的新增候选（7条因接续失败或归属不唯一而排除 `gap_model_not_continuous_or_ambiguous`）
  - 要求达到**10%模型覆盖率**，排除掉9,202条（`model_coverage_below_10pct`）
  - **去重**：排除掉7条
    - 先按rmsk证据`精确单条＞多条＞近似单条`处理（5 `lower_evidence_overlap`）
    - rmsk证据同档、同链、同模型、同ERV大类，且两条HERVarium候选之间双向覆盖均≥80%时，判为重复，优先保留`rmsk`支持bp更多的一条
    - 同档去重后仍有冲突的候选都排除（2 `equal_evidence_overlap`）
    - 两条都是精确单条命中、链或模型不同，且重叠不超过较短候选长度的20%时，可以同时保留
  - 最终新增4,987个独立internal（`added_internal`）

**之后看新增LTR**：一部分是作为solo LTR，一部分是给internal补侧翼LTR
- **先核对原始注释**：
  - 先与作者提供的最终结果bed核对，不一致则排除：主染色体上有536,568条`solo`和21,389条`5prime`或`3prime`进入核验
  - **与Telescope LTR同链、同模型、同坐标**的记录记`duplicate_telescope_ltr`排除，只保留原Telescope片段，涉及1,418条solo和6,630条侧翼
  - **与Telescope同链`exon`重叠**，记`overlap_telescope_exon`排除，涉及982条solo和4,264条侧翼
- **侧翼LTR**：
  - 关联目标是Telescope位点时，通过已建立的internal关联确定对应的internal位点
  - 要求有**明确归属**：HERVarium记录了侧翼LTR是属于哪个internal的3'还是5'，为了尽量避免重复以及控制LTR数量，我们没有使用`role=both`，即同时作为两条internal的3'和5'的记录
  - 要求LTR**与关联internal：同染色体、同链、同大类，原始距离**（HERVarium配对表里的`dist5`或`dist3`）以及**与对应HERVarium internal的间隔均须≤200bp**
  - 同时要求**家族配对**；如果家族或LTR模型映射缺失时，可用Telescope同大类、同侧的模型配对（查它的原注释里是否出现过同样的`internal模型-LTR模型-ERV大类-5′/3′侧别`组合）
  
    例如，Telescope的`HERVW_1p33a`在ERV1的`HERV17-int`两侧都注释了`LTR17`。如果另一个ERV1候选也是给`HERV17-int`补5′侧的`LTR17`，就可以用这个已有位点的5′配对作依据

    - 关联目标为Telescope位点时，从HERVarium internal记录指向的internal出发，沿候选所在的5′或3′侧，在同一目标位点的`exon`中查找间隔为0–200bp的最近一条。如果**最近一条是Telescope原注释的LTR**，且标记为`ltr`或该侧对应的`ltr5`／`ltr3`，就保留原LTR，把新增候选记为`flank_pair_not_qualified`排除
    - 关联目标为ERVL-MaLR位点时，由于telescope不提供ERVL-MaLR的家族对应，所以不进行这一步过滤
    上述条件排除10,151条（`flank_pair_not_qualified`）
- **`rmsk`核验**：Solo共排除124,483条，侧翼共排除94条。最终有409,685条solo和250条侧翼通过`rmsk`核验
- 查LTR**是否与已定稿的新增internal冲突**：如果两条候选的模型或链方向不同，各自都有精确单条`rmsk`证据，而且共有bp不超过较短候选长度的20%，就允许同时保留；其余与已定稿新增internal重叠的LTR排除（`overlap_added_internal`），涉及58条solo、0条侧翼
  - 侧翼还要检查它与所指internal之间的间隔：如果间隔内已有其他位点的计数片段，就排除该侧翼，记`intervening_locus`（后面还会进行一次）
- 把剩下的solo和侧翼放在**一起去重**：沿用上一步允许两个候选同时保留的条件，对其余重叠按以下顺序处理
  - 按`精确单条＞多条＞近似单条`排序：如果一条LTR和已经保留的、更高一档证据的LTR发生重叠冲突，就排除证据较低的这一条（`lower_evidence_overlap`），排除684条solo、0条侧翼
  - 同一档证据内，先找重复记录：两条LTR同链、同模型、同ERV大类，且共有bp分别占两条LTR各自长度的至少80%，就视为重复。在重复中先选有internal指向的一条；若两条都有指向或都没有指向，再选`rmsk`实际支持的基因组bp较多的一条，仍相同则按`source_id`降序取排在前面的一条（`duplicate_candidate`），这一步排除0条
  - 若仍有重叠冲突，就排除冲突双方（`equal_evidence_overlap`），本批排除687条solo、0条侧翼
  
    注：这里“同一档去掉重复记录后仍有重叠冲突”不是说`source_id`也相同，是因为如果两条solo LTR都属于“近似单条”，也同链、同模型、同ERV大类，但双向覆盖率只有50%，低于判重要求的80%，所以两条都会走到下一步；此时它们仍然重叠，证据又同档，按规则两条都排除
- **复查侧翼与目标之间的间隔**：如果这一轮选出的其他LTR也在侧翼与目标之间形成了其他位点的计数片段，就移除该侧翼，对剩余LTR重新判重，前后两次间隔检查合计排除4条侧翼，记`intervening_locus`
- 最终独立收录408,256条solo，记`added_solo_ltr`；246条侧翼作为`ltr5`或`ltr3`的`exon`写入目标`gene_id`，记`added_flank_exon`，其中6条补给Telescope位点，240条补给新增internal

**结果文件说明**：
- `herv_loci_final.hg38.gtf.gz`：包含三大类hERV（ERV1、ERVK、ERVL）的主gtf
- `malr_loci_final.hg38.gtf.gz`：只包括ERVL-MaLR的gtf
- `build_summary.tsv`：记录候选输入量、筛选去向、`rmsk`证据类型和最终位点数

| 输入项目               | ERV1、ERVK、ERVL | ERVL-MaLR |    合计 |
| ---------------------- | ---------------: | --------: | ------: |
| Telescope原位点        |           14,203 |         0 |  14,203 |
| HERVarium internal候选 |                — |         — |  48,855 |
| HERVarium Solo LTR候选 |          238,179 |   298,389 | 536,568 |
| HERVarium侧翼LTR候选   |           20,486 |       903 |  21,389 |

- Telescope原注释有14,968个位点，限制到主染色体后纳入14,203个
- HERVarium internal最开始因为没给大类信息

| 输出项目              |       主GTF |    MaLR GTF |        合计 |
| --------------------- | ----------: | ----------: | ----------: |
| 保留的Telescope原位点 |      14,203 |           0 |      14,203 |
| 独立新增internal位点  |       3,831 |       1,156 |       4,987 |
| 独立新增Solo LTR位点  |     186,880 |     221,376 |     408,256 |
| **最终位点总数**      | **204,914** | **222,532** | **427,446** |
| 补入目标位点的侧翼LTR |          81 |         165 |         246 |
| 全部计数片段          |     246,473 |     222,697 |     469,170 |

- 注：补入的侧翼LTR是作为一个位点里面的`exon`行，而不是独立位点

**结果gtf总结**：
- 位点数的增长主要来自Solo LTR
  - 主GTF从14,203个Telescope位点增加到204,914个，新增部分以186,880个Solo LTR为主
  - 主GTF和MaLR GTF的Solo LTR候选最终保留率分别为78.5%和74.2%
  - 两份GTF合计收录的408,256个Solo LTR中，329,965个（80.8%）可以在原始UCSC rmsk中核对到坐标完全一致的单条记录
- 新增internal和侧翼少
  - 26,730条internal进入`rmsk`核验，14,208条拿到合格证据，其中9,202条随后在10%模型覆盖率这一步被排除
  - 21,389条侧翼LTR输入中，6,630条与原Telescope LTR精确重复，4,264条与原`exon`同链重叠，10,151条未通过归属、配对或位置检查；剩余344条进入`rmsk`核验，250条通过，其中4条因与目标之间夹有其他位点而排除，最终补入246条
- 位点级和大类级计数有明确的注释依据，家族级汇总的覆盖范围较小
  - 主GTF新增Solo LTR中，73,200个有唯一家族，21,354个有多个候选家族，92,326个家族未定
  - 3,831个新增internal中仅561个有唯一家族

**我们使用的位点id**（`gene_id`）：
- 独立新增位点统一按`模型_染色体_起点_终点_方向`命名；家族唯一时加`家族_`前缀；起止坐标为1-based、两端包含；`plus`表示正链，`minus`表示负链。例如`HERVW_LTR17_chr1_30229414_30230274_plus`依次表示HERVW家族、LTR17模型、chr1、起点、终点和正链
  - 家族不唯一对应时把候选家族保存在gtf属性栏的`family_candidates`字段中
- 补入的侧翼LTR沿用目标位点的ID：例如chr3上的`MLT2A1`作为5′侧`exon`，与internal共用`HERVL_HERVL-int_chr3_20872125_20873007_plus`，HERVarium原始记录的编号另存于各新增`exon`的`source_id`字段；ID中的`20872125`是internal起点，补入侧翼后`gene`行的起点是`20871639`
- 例如：
  - Telescope原位点：直接沿用原注释的`locus`，例如`HERVW_1p33a`
  - 模型名有唯一家族对应的独立新增Solo LTR：标出对应的家族名，例如`HERVW_LTR17_chr1_30229414_30230274_plus`
  - 模型名对应多个家族的独立新增Solo LTR：只用模型名，例如`LTR2_chr1_15802123_15802583_plus`
  - 家族未定的独立新增internal：`MER31-int_chr1_3659159_3659675_minus`
  - MaLR GTF中的新增Solo LTR：`MLT1A_chr1_30694_30848_plus`

---

补充`families.tsv`：
- 在[SnapShot: Human endogenous retroviruses](https://www.cell.com/cell/fulltext/S0092-8674(21)01491-4)中，作者给了一个hERV家族与LTR模型的对应表（包括40个LTR模型），我们把这个表与telescope给的那个表整合，SnapShot中：
  - 32个在Telescope表中已有对应
  - 有7个名称（如`PTR5`、`MER9`和`LTR40`）在HERVarium、rmsk和Dfam里都查不到同名模型或可确认的别名
  - 最终补了`LTR16D → ERV316A3`这个对应关系
- 在[Classification and characterization of human endogenous retroviruses; mosaic forms are common](https://link.springer.com/article/10.1186/s12977-015-0232-y)中，作者根据整段DNA和内部Pol蛋白的相似性等证据也划分了一些LTR与hERV家族的对应
  - 正文先看表4的`HERV clade`和`Repbase identifiers`两列；例如`MER65`这一行，`Repbase identifiers`写的是`MER65/MER65C`，所以把`MER65C`记到`MER65`组。这里只收录至少有一条典型前病毒链的分组，所以还需要查补充材料
  - Word先定位`5.2. The chosen HERV groups`，再在文档中搜`Its LTR`，一共搜到51处，常见写法有`Its LTR is`和`Its LTRs are`，直接写`LTRs are`的段落也一起看。先往上找家族标题，再读前后文确认`Its`指哪一组，接着找`The internal sequence is`、`Its internal portion is`这类写internal的句子
    
    比如`MER84`（`10530`）先写`Its LTR is MER84`，紧接着写`The internal sequence is MER84-INT`，这一对可以直接补。后面`It is related to`是在说相关性，`MER83 was joined with MER84`之后的`Its LTR is MER83`则是接着说`MER83`，所以`MER84-int`行只补`MER84`
  - 把明确的配对和Telescope原表里同一家族的那一行比较，已有的保留，缺的按项目里的`repName`补上。遇到旧名就查正文表4或Dfam、UCSC的名称对照。只写到总称、`similar to`这类相似性说明，或没说清具体配对的先不补
    
    例如`HUERSP1`（`10910`）条目列了几个Repbase名称，括号里的`in the latter case it uses LTR19b and LTR19c`指最后一个`LTR25-INT`。单独的`LTR25`（`10950`）条目写的是`Its LTR is LTR25`，所以`LTR19B/C`只记在注释里，`LTR25`行只留`LTR25`。对照原表，这篇文章一共补了14个对应
  
    该文章中把`LTR21A`划分给`HERVH48-int`，Telescope原表把`LTR21A`配给`HERVFH21`，HERVarium里也能看到这两种组合，于是我们把`LTR21A`同时写在`HERVFH21`和`HERVH48`两行
- 得到了新的[families.tsv](https://lwstkhyl.me/api/download/A_new_start%2Fdata%2Fherv_annotation%2Ffamilies.tsv?)，前面的结果链接为加上这个对应关系之后的新结果

位点的重叠情况：不考虑Telescope自己或HERVarium自己的重叠，telescope与HERVarium之间的重叠这个之前我们在去重时已经排除了，现在有一种比较诡异的情况，有11个位点的坐标和模型标注都高度一致，只有正反链的区别
- 以chr11为例，同一段1,194bp的`HERV3-int`在`rmsk`里是负链，Telescope把它纳入正链位点，HERVarium则沿用负链命中
- 在Stellarscope这种计数工具里，理论上是会区分链正反的（比如参数`--stranded_mode F`）
- 可以先保留，等整合转录本证据时一起判断是应该用telescope的还是HERVarium的

##### try3

总体思想：不直接排除varium的位点
- 关于分类表：varium里面没有家族对应的LTR应该归到哪个家族，是否根据varium的LTR和internal的匹配记录去补分类表？可以把分类表加几列（在varium里面出现的、在论文word里面记述的）
- 侧翼LTR：role=both保留，为了避免重复计数可以归给其中一边；对于varium与telescope有overlap的情况，如果telescope和varium都在200bp以内就取并集，如果不在200bp以内变solo
- internal：varium与telescope取并集，如果是同一个LTR模型就算成一个，不同就算成两个独立的internal
- 总体思想：不直接排除varium的位点，因为最开始已经与rmsk对照过，所以能确保进入这一步的位点都是有依据的，所以能合并的尽量合并，合并不了的算独立位点

##### 概览

把ERVL-MaLR也合并进去
- hERV class分布：每个gene_id计为一个位点（即把internal和其侧翼LTR一起算）

  ![AD_1](/upload/md-image/other/AD_1.jpg){:width="500px" height="500px"}
- hERV group分布：按`families.tsv`中列出的分组，只取有唯一group的位点（94,054个）

  | Group归属    | 含internal位点 | Solo LTR位点 |
  | ------------ | -------------: | -----------: |
  | 可唯一归组   |         14,764 |       82,305 |
  | 跨group候选  |              0 |       12,249 |
  | 无family标签 |          4,426 |      313,702 |
  | 两份GTF合计  |         19,190 |      408,256 |
  
  ![AD_5](/upload/md-image/other/AD_5.jpg){:width="600px" height="600px"}
- LTR种类分布：一个位点的多个侧翼LTR也算成多个LTR
  
  构建时，整条LTR位于该位点internal总体跨度的左侧或右侧，才会结合链向标为`ltr5`或`ltr3`；与internal总体跨度相交的片段保留`ltr`标签（即图上的“未分侧LTR”）
  
  ![AD_2](/upload/md-image/other/AD_2.jpg){:width="600px" height="600px"}
- 位点长度：

  ![AD_3](/upload/md-image/other/AD_3.jpg){:width="600px" height="600px"}
- 染色体密度：每个点表示一个窗口内的位点密度，按位点的中点把位点分入每个窗口
  
  ![AD_4](/upload/md-image/other/AD_4.jpg){:width="800px" height="800px"}
- 各class的位点数量与覆盖长度：
  
  ![AD_6](/upload/md-image/other/AD_6.jpg){:width="500px" height="500px"}

  - ERVL-MaLR的位点数是ERV1的两倍多，两类覆盖的基因组长度却几乎相同
  - 四类合并后共覆盖190.32Mb，占24条主染色体总长的6.16%
- 各class的Internal侧翼类型分布：用`ltr5`和`ltr3`标签将19,190个含internal的位点分为双侧、仅5′、仅3′和无明确侧翼
  
  ![AD_7](/upload/md-image/other/AD_7.jpg){:width="600px" height="600px"}

- 与宿主基因的位置关系：将位点实际`exon`与GENCODE v49相交，不区分正反链，以≥1bp为阈值；同一位点优先归为外显子重叠，其次为仅内含子重叠
  
  ![AD_8](/upload/md-image/other/AD_8.jpg){:width="600px" height="600px"}

#### 长读长数据处理

**两种长读长测序数据**：
- **ONT**：通过检测核酸经过纳米孔时引起的电流变化，再通过basecalling将信号转换为碱基序列。下载得到FASTQ，说明电流信号到碱基序列的转换已经完成，本次脚本直接从FASTQ开始处理
- **PacBio**：利用同一个SMRTbell分子的多次读取结果，计算一条一致性序列，提高序列准确性。这里合并的是同一测序分子的多次观测，并不是把某个基因的所有reads合成一条
  - 环形一致性测序(**CCS**, Circular Consensus Sequencing)：测序时，将一个DNA片段的两端连接发夹接头，形成SMRTbell模板，聚合酶沿模板运行，多次读取这个DNA片段，得到多次测序结果；最后软件综合这些结果，减少随机测序错误，最终输出一条更准确的序列，即CCS read
  
    CCS主要提高碱基准确性，不能直接说明这条read已经去除建库引物、覆盖完整RNA，或不存在技术串联，所以后面仍然需要Lima、Cutadapt和转录本结构质控
- 需要考虑两个问题：
  - 序列准确性：read中的碱基是否可靠。CCS主要解决这一问题
  - 分子及转录本结构：read是否仍含引物、方向是否正确、是否包含技术串联、是否覆盖真实RNA端点。这些还需要后续检查

**使用的软件**：
- **ONT**：
  - pychopper：识别建库引物、统一方向，并回收部分串联片段
    - 建库时加到cDNA两端的引物，相当于能够识别的边界标记。找到它们的位置和方向后，软件就能判断哪些序列位于有效引物组合之间，并将相应片段截取、定向
    - 输出分为三类：
      - single：正常识别的有效双引物reads
      - rescued：从复杂引物结构中回收的有效片段
      - unclassified：未能确定有效引物组合的reads

      前两种直接纳入主流程
    - 一条测序read中包含两个具有有效引物边界的片段，pychopper可能将其拆成两条输出
  - Cutadapt：去除识别到的3′poly(A)尾，保留处理后至少50nt的reads
    - poly(A)通常是RNA加工时添加的尾部，不对应基因组中连续编码的一段外显子序列
- **PacBio**：
  - 先恢复CCS名称，为Lima准备输入：原来read名称是`@SRR31437231.1 m64077_210213_204517/0/ccs length=3217`，现在把第二个字段恢复为主read ID，使Lima能够按原始CCS命名识别输入，同时记录新旧ID的对应关系
    - ONT没有这一步，是因为当前pychopper处理不需要恢复这种PacBio专有的CCS名称
  - Lima：与pychopper的目标相同，都是找到符合预期的引物组合，去除引物，确定方向，但它使用的是PacBio Iso-Seq对应的引物和处理规则
  - cutadapt：进一步扫描残留引物，分离暂不适合用于主结构发现的reads；对未检出残留引物的组进行poly(A)处理（与ONT部分相同）
  - 官方常见路线是在Lima后用`isoseq refine`处理poly(A)和人工串联，输出FLNC(Full-Length Non-Concatemer reads)，但因为要求的lima输入是PacBio BAM格式，而我们的原始数据是fastq

---

**为什么短读长和长读长处理流程不同**：
- 长读长分析需要保留并检查整条read的外显子组合和两端信息
- 短读长数据的建库结构不同于长读长，所以去接头、处理poly(A)等步骤不能直接套用另一种文库的引物序列和判断规则
- 短读长和长读长RNA都需要剪接比对，但一条长read可能跨越更多外显子，也可能包含不同特点的错配、插入和缺失
- 后续输出目标：
  - 常规短读长bulk表达分析：基因或转录本×样本的表达矩阵
  - 长读长参考构建：转录本的外显子结构、端点、支持reads和样本来源

##### 数据预处理

- ONT(SRP456327)：pychopper按PCS111识别引物、定向并拆分部分串联reads，将正常输出与回收的有效读段(rescued reads)合并，再去除poly(A)，未分类reads单独保留
- PacBio Iso-Seq(GSE282551)：恢复原始CCS名称并保存对应表，使用Lima去引物、定向，单独保存仍含已知引物的reads，再处理poly(A)。输出称为“处理后的CCS”，后续继续核查转录本结构
- 质控：SeqKit统计全部reads；NanoPlot分别使用处理前后的前10万条reads生成预览图，最终长度下限为50nt

[完整脚本下载](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FAD_longread_preprocess_20261026.zip?)

```sh
cd /public/home/GENE_proc/wth/ADnew/longread/AD_longread_preprocess_20261026
bash submit.sh all
```

具体步骤：

```sh
# 统计全部原始reads
seqkit stats -j "$threads" -a -T "$input_fastq" \
    > "$run_dir/raw_stats.tsv"
# ONT：识别引物、定向和拆分串联reads
pychopper -k PCS111 -m phmm -Q 7 -z 50 -t "$pychopper_threads" \
    -r "$run_dir/pychopper.pdf" -S "$run_dir/pychopper.tsv" \
    -u "$work_dir/unclassified.pipe" -w "$work_dir/rescued.pipe" \
    "$input_fastq" "$work_dir/single.pipe" \
    > "$run_dir/pychopper.stdout.log" 2> "$run_dir/pychopper.log"
# 合并正常reads和回收片段，去除poly(A)，保留处理后至少50nt的reads
pigz -dc -- "$work_dir/single.fastq.gz" "$work_dir/rescued.fastq.gz" \
    | cutadapt -j "$threads" --poly-a -m 50 \
        --json "$run_dir/cutadapt.json" \
        -o "$work_dir/prepared.tmp.fastq.gz" - \
        > "$run_dir/cutadapt.log" 2>&1
# PacBio：恢复CCS名称，再使用Lima去引物和定向
python "$code_dir/normalize_pacbio_names.py" "$input_fastq" \
    "$work_dir/ccs.native.fastq.gz" "$run_dir/read_id_map.tsv.gz" \
    > "$run_dir/restore_names.log" 2>&1
# Lima
lima "$work_dir/ccs.native.fastq.gz" \
    "$code_dir/pacbio_primers.fasta" "$work_dir/lima.fastq.gz" \
    --isoseq --split-named -j "$threads" \
    > "$run_dir/lima.log" 2>&1
# 分离仍含已知引物的reads
cutadapt -j "$threads" -e 0.1 -O 18 --action=none \
    -b "file:$code_dir/pacbio_residual_primers.fasta" \
    --untrimmed-output "$work_dir/no_residual_primer.fastq.gz" \
    --json "$run_dir/residual_primers.json" \
    -o "$run_dir/reads.residual_primer.fastq.gz" "$lima_fastq" \
    > "$run_dir/residual_primers.log" 2>&1
# 对没有检出残留引物的reads去除poly(A)并筛选长度
cutadapt -j "$threads" --poly-a -m 50 \
    --json "$run_dir/cutadapt.json" \
    -o "$work_dir/prepared.tmp.fastq.gz" "$work_dir/no_residual_primer.fastq.gz" \
    > "$run_dir/cutadapt.log" 2>&1
# ONT/PacBio：确定最终FASTQ，并统计全部处理后reads
mv "$work_dir/prepared.tmp.fastq.gz" "$run_dir/reads.prepared.fastq.gz"
seqkit stats -j "$threads" -a -T "$run_dir/reads.prepared.fastq.gz" \
    > "$run_dir/prepared_stats.tsv"
# 分别取处理前后的前10万条reads生成质控预览
seqkit head -j 2 -n 100000 "$input_fastq" \
    -o "$qc_dir/raw.preview.fastq.gz"
seqkit head -j 2 -n 100000 "$run_dir/reads.prepared.fastq.gz" \
    -o "$qc_dir/prepared.preview.fastq.gz"
for stage in raw prepared; do
    NanoPlot -t 4 --fastq "$qc_dir/$stage.preview.fastq.gz" \
        --loglength --plots dot --no_static --tsv_stats \
        --outdir "$qc_dir/$stage" > "$qc_dir/$stage.log" 2>&1
done
```

[结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2FAD_longread_preprocess_res.zip?)

| 平台   | run数 |     原始reads | 处理后reads | 输出/原始数量比 | 处理后各run均长 |
| ------ | ----: | ------------: | ----------: | --------------: | --------------: |
| ONT    |    12 | 1,331,089,445 | 604,942,340 |          45.45% |       386–713nt |
| PacBio |    30 |   102,976,672 |  94,984,163 |          92.24% |   2,268–3,490nt |

- ONT平均读长较短
- PacBio的SRR31437239的输出比为76.31%，其余样本为90.51%–94.21%
- 先保留全部run进行比对

##### 比对到基因组

使用之前hERV注释构建时确定的GRCh38 primary和gencode.v49 primary的组合

试运行：[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FAD_longread_reference_20261102.sbatch?) \| [结果](https://lwstkhyl.me/api/download/A_new_start%2Fres%2Falign_test_res.zip?)

正式运行：[代码](https://lwstkhyl.me/api/download/A_new_start%2Fscript%2FAD_longread_align_20261109.zip?)

```sh
# test
cd /public/home/GENE_proc/wth/ADnew/longread
sbatch AD_longread_reference_20261102.sbatch
# 正式运行
cd /public/home/GENE_proc/wth/ADnew/longread/AD_longread_align_20261109
bash submit.sh all  # /public/home/GENE_proc/wth/ADnew/longread/02_alignment/
```

两个长读长数据集的测序质量：

| 指标                                      | SRP456327·ONT，12个run | GSE282551·PacBio CCS，30个run |
| ----------------------------------------- | ---------------------: | ----------------------------: |
| 原始平均Q值                               |            12.30–13.48 |                   30.13–33.09 |
| 预处理后平均Q值                           |            14.27–14.70 |                   30.77–33.89 |
| 原始平均读长                              |            463–1,130nt |                 2,364–3,635nt |
| 预处理后平均读长                          |              386–713nt |                 2,268–3,490nt |
| 预处理后reads总数                         |               约6.05亿 |                     约9,498万 |
| 预处理后≥2kb的reads占比                   |                  4.52% |                        71.19% |
| 总体比对率                                |                 80.54% |                        99.94% |
| 已比对reads中MAPQ≥20的比例                |                 91.40% |                        99.61% |
| 已比对reads中主比对覆盖read长度≥80%的比例 |                 97.01% |                        99.33% |

- Q值：碱基识别的质量分数，表示测序软件对“这个碱基读对了”的置信程度。Q越高，预估读错的概率越低
  
  $$Q=-10\log_{10}(p),\qquad p=10^{-Q/10}$$

  p是碱基被读错的预估概率。Q每增加10，预估错误概率降低到原来的十分之一

  | Q值 | 预估错误概率 | 直观理解                  |
  | --- | -----------: | ------------------------- |
  | Q10 |          10% | 平均每10个碱基约错1个     |
  | Q20 |           1% | 平均每100个碱基约错1个    |
  | Q30 |         0.1% | 平均每1,000个碱基约错1个  |
  | Q40 |        0.01% | 平均每10,000个碱基约错1个 |

总结：ONT仍有约2,733万条≥2kb的reads，以及约9,846万条主比对含剪接的reads，能够提供大量候选结构证据；PacBio对应约6,762万条和8,297万条。PacBio对较长转录本的结构支持更充分，ONT可以增加候选位点的read支持和跨数据集验证
- PacBio整体质量较好，各run表现也比较一致：预处理输出read数占原始read数的92.24%，除`SRR31437239`为76.31%外，其余run均为90.51%–94.21%；`SRR31437239`保留下来的reads仍有99.91%能够比对，因此目前可以继续使用
- ONT的主要限制是读长偏短，同时原始Q值较低：预处理后85.04%的reads短于1kb；≥2kb的reads比对率达到99.98%，说明保留下来的长reads有很好的基因组匹配表现

#### 已有转录本注释

大致思路：先加已有转录本注释（SERVE等基于转录本构建的hERV注释，也包括转录端点资源），再加长读长（先看看现有数据是否足够），用短读长bulk RNA-seq作验证，看加上我们自己的长读长数据后有什么改变
- SERVE：优先接入`Brain_BA9_HERV.gtf`和`Brain_Cortex_HERV.gtf`这两个前额叶相关脑区，SERVE组装前排除了与GENCODE转录本重叠的reads，因此还需要其他资源补充hERV与宿主外显子的连接
- TEscape：补充包含hERV片段的基因相关RNA
- FANTOM5、PolyASite：分别给RNA的5′端和3′切割加尾位置提供证据
- GTEx TE-TSS：补充哪些已知转录本的注释起点位于TE内、这些转录本在哪些组织表达

// todo
- 找嵌合转录本，能不能直接在已有转录本注释和长读长这步就注释出来，什么样的才算嵌合（读穿应该不算）
长读长给一个宽松标准然后短读长验证，短读长是否要补一些新的转录本
- SERVE/TEscape只看脑组织的

##### SERVE

使用GTEx的9,466份RNA-seq数据，涉及686位供体和42个组织部位，最终鉴定了13,889个表达的hervRNA基因
- **提取与HERV相关的reads**
  - 使用STAR v2.7.5c将每份样本的RNA-seq数据比对到GRCh38，参考基因注释为GENCODEv31；使用two-pass模式，先发现剪接位点，再利用这些信息完成第二轮比对
  - 以HERVd的基因组注释为参考，使用sambamba从BAM中提取与HERV区域重叠的比对记录，并排除与GENCODE转录本重叠的reads
- **逐样本组装转录本**
  - 使用Trinity v2.1.1进行genome-guided de novo assembly
    
    基因组引导：先利用reads的基因组比对位置，把来自相近区域的reads划入同一组，再由Trinity根据reads之间的序列重叠和连接关系进行组装
  - 对组装得到的转录本进行两方面核验：
    - 表达支持：使用Bowtie2和RSEM，将样本reads与组装转录本进行比对及定量，要求RSEM估计的`expected_count>5`
    - 基因组定位：使用GMAP将组装转录本回贴到GRCh38，要求序列一致性identity≥96%
  - 通过gffread过滤含超过默认10kb内含子的模型，以及具有非典型剪接位点的多外显子模型
  - 检查回贴的RNA外显子是否与原HERVd候选区域相交
  - 需要注意的是：GTEx常规RNA-seq采用非链特异性的poly(A)文库，作者根据转录本命中的HERVd元件方向给模型赋予方向，如果同时命中两种方向则赋为`.`。因此，SERVE发布GTF里的`+/-`应理解为作者推定的转录本方向，与我们的位点比较方向时，需要保留这一信息
- **在每个组织内合并不同样本的转录本**：使用TACO v0.7.3进行跨样本转录本整合：把同一基因组区域的各样本RNA模型放在一起，构建剪接图，并利用输入模型的表达量和外显子连接信息推断一组代表性转录本
  - 使用TPM作为TACO的输入表达量
  - 筛选：
    - 候选在该组织至少50%的样本中被检出
    - 转录本长度≥200bp
    - 再次使用GMAP回贴基因组，保留可以唯一定位的候选
- **重新定量并筛选表达的hervRNA**
  - 将上述候选RNA注释与GENCODE合并，再使用STAR和RSEM对原始RNA-seq数据进行定量
    - 以SERVE的`gene_id`为单位，同一个`gene_id`下可以有多个异构体
    - 要求在一个组织至少50%的样本中满足count>5且TPM≥0.1
  - 使用gffread在不同组织之间归并重复的hervRNA基因，得到13,889个统一ID，并用HERVd判断其来源类型

**数据**：

| 文件                                          | 内容及用途                                                         |
| --------------------------------------------- | ------------------------------------------------------------------ |
| `SERVE-v1.0.0.zip`中的42份`*_HERV.gtf`        | 各组织的转录本结构，为本次合并的主要输入                           |
| `13059_2022_2804_MOESM2_ESM.xlsx`             | 论文补充表，主要关注Table S2和Table S3                             |
| `SERVE-v1.0.0.zip`中的`HERV_noncoding.bed.gz` | 作者提取HERV相关reads时使用的HERVd基因组注释，可辅助解释未匹配候选 |

- `Brain_BA9_HERV.gtf`：
  - 第6列是TACO给出的异构体相对丰度分值：丰度最高的异构体分值为1000，其他异构体的分值按其相对于最高丰度异构体的比例计算，例如分值71表示该模型的估计丰度约为主要异构体的7.1%
  - 第9列`gene_id "Brain_BA9_HERV_G100"`是SERVE在BA9组织中注释的一个hervRNA基因，`transcript_id "Brain_BA9_HERV_TU129"`是该组中的一个具体转录本
- Table S2：作者跨组织归并后的13,889个herv RNA
  - `HERV_ID`：作者统一后的RNA基因ID，包括`HERV_00000001`等编号及少量已有基因名称
  - `Type`：作者根据HERVd判断的来源类别，包括`solo_LTR`、`truncated`、`chimeric`、`full_length`
  - `Subtype`：进一步的结构分类，如`chimeric solo_LTR`等
  - `HERVd_element`：对应的HERVd元件ID，可包含多个元件
  - `HERVd_coordinate`：对应HERVd元件的基因组坐标
  - `Family`：对应的HERVd重复模型或家族名称
  - `Protein_coding_prediction`：作者通过CPC2、CPAT和Pfamscan获得的编码潜力预测
  - `Expression_pattern`：单一组织部位表达、多个组织部位表达或广泛表达（≥40个组织部位）
- Table S3：一行代表一个组织，7列依次为组织部位、组织缩写、组织大类、样本量、reads数量均值和标准差、表达的HERV基因数（组织特异数/总数）、平均hervRNA表达占比
- `HERV_noncoding.bed.gz`：495,903条基因组注释，采用BED12格式

**合并方法**
- **整理SERVE转录本**：SERVE按组织提供各自的转录本GTF，我们把这些GTF汇总成一张跨组织的转录本结构表
  - 染色体、链方向、每个外显子的起止坐标都一致：计为1个转录本结构，保留所有原始`transcript_id`和组织来源
  - 任一项不同：分别保留
- **与我们构建的hERV位点相交**：读取实际`exon`片段，按`gene_id`分组
  - 对每对RNA与位点计算：
    - 重叠bp，使用RNA外显子并集（同一条转录本的所有`exon`行覆盖的基因组位置）和原位点实际片段并集的交集长度
    - RNA覆盖比例，重叠bp/RNA外显子并集长度
    - 位点覆盖比例，重叠bp/hERV位点实际片段长度
    - 命中的片段类型，使用我们构建的GTF的`geneRegion`，区分`internal`、`ltr5`、`ltr3`和`ltr`
  - 记录支持片段：
    - RNA完整覆盖位点：可以提供该位点全部片段被包含在RNA中的证据
    - RNA全部位于某个较长的hERV位点内部：可以提供该位点局部被转录的证据，记录实际覆盖的片段
    - RNA与位点仅部分相交：记录实际交集，按最终确定的重叠门槛判断
    - 一条RNA命中多个hERV位点：每个位点独立判断，分别建立关联
    - RNA只落在原hERV位点的片段间空档中：记为位点空档重叠，实际片段支持为0
    - hERV位点只落在RNA被剪掉的内含子中：记为内含子重叠，实际外显子支持为0
    - RNA与位点的注释方向不同：保留关联及两个方向
    - SERVE和原GTF的家族名称不一致：保留两个来源的名称，坐标关系照常判断

几个关键问题：
- **是否只保留TACO分值为1000的主要异构体**：先保留，为了尽可能全面，可以等后续长读长和bulk数据再验证
- **怎样判断部分重叠是否足够**：
  - 不能沿用我们以前合并internal注释时双向覆盖率≥80%的规则：例如，`Brain_BA9_HERV_TU1308`是一条918bp的RNA，全部位于`HML3_1p33`的实际片段中，该hERV位点共有7,012bp，因此两个覆盖比例分别为100%和13.1%。这条RNA仍然提供了很明确的局部结构证据
  
  | 位点                                  | 位点长度 | 与SERVE的重叠 | 实际情况                |
  | ------------------------------------- | -------: | ------------: | ----------------------- |
  | `MLT1D_chr20_44095759_44096228_minus` |    470bp |           2bp | RNA刚好擦过LTR的边界    |
  | `MLT1E2_chr22_20443755_20443765_plus` |     11bp |          11bp | RNA覆盖了整个短MaLR片段 |

  - 短位点只要覆盖全部就算，长位点按百分比？按重叠bp数？
    - [Rebollo等在果蝇研究中](https://peercommunityjournal.org/item/10.24072/pcjournal.457.pdf)用单条长read覆盖TE位点至少10%来辅助把read分配到具体TE拷贝；[Ramsay等研究灵长类lncRNA时](https://link.springer.com/article/10.1186/s12864-017-3568-y)要求TE覆盖至少一个RNA外显子的10%，用来标记哪些外显子包含TE序列
    - [Kapusta等](https://journals.plos.org/plosgenetics/article?id=10.1371%2Fjournal.pgen.1003470)用外显子与TE重叠≥10bp来识别含TE的lncRNA，再另外统计TE占RNA的比例；[Marasca等在研究人T细胞时](https://www.nature.com/articles/s41588-021-00989-7)，用外显子与LINE1位点重叠≥20bp来识别含LINE1的转录本
  
    一个示例：用交集bp数作分子，位点覆盖率除以原GTF中该位点实际片段的总长度，RNA覆盖率除以这条转录本实际外显子的总长度

    | SERVE中的实际关联                                     |      位点覆盖率 |     RNA覆盖率 | 如果只用覆盖率≥10%筛选                             |
    | ----------------------------------------------------- | --------------: | ------------: | -------------------------------------------------- |
    | 一条Cortex RNA的470bp全部落在`HERV3_14q24.2`的5′LTR内 | 470/7,014＝6.7% | 470/470＝100% | 用位点覆盖率会漏掉，实际上它覆盖了这段5′LTR的79.8% |
    | 一条BA9 RNA完整覆盖了74bp的`MER54A`solo LTR           |     74/74＝100% |  74/813＝9.1% | 用RNA覆盖率会漏掉，尽管整段LTR都出现在RNA里        |
    | 一条RNA只擦到chr11一个46bp的`MLT1E2`片段的边缘        |     5/46＝10.9% |   5/602＝0.8% | 用位点覆盖率会通过，实际交集只有5bp                |

  - 同时计算两个覆盖比例，用它们说明RNA支持了位点的哪一部分；筛选先用“重叠≥20bp，或同一条RNA完整覆盖原位点的全部实际片段”
- **如果SERVE转录本没有命中我们的任何位点（是否补充新位点）**：暂时不补充

##### TEscape

使用PacBio MAS-ISO-seq，覆盖6种细胞状态，获得超过2.35亿条长读段。神经相关样本来自iPSC分化体系，研究中还测了肝祖细胞、脂肪祖细胞和分化后的脂肪细胞
- **清理长读段并比对**：用PacBio Pigeon流程拆分带引物的测序数据，识别对应的cDNA读段
  - 对带细胞条码的文库，还提取UMI和细胞条码，做条码校正和去重
  - 之后把读段用pbmm2 v1.16.0的Iso-Seq预设比对到hg38
- **逐样本组装整个转录组**：用IsoQuant v3.6.1，以GENCODE v47为参考，从比对结果识别已有转录本及新的外显子结构
  - 开启了报告新单外显子转录本的选项，所以没有剪接接头的RNA也能进入后续筛选
- **筛除疑似技术产物，并要求读段支持**：用SQANTI3 v5.2.2检查结构
  - 转录本3′端下游20bp内含≥12个A时，标记为可能的内部引物产物
  - 多外显子模型要求剪接接头均为经典类型，并排除带逆转录模板切换接头的模型
  - 每条入选模型至少有5条reads支持，Cell Village数据还要求在至少2名供体中观察到
- **按TE叠筛选，再汇总发布**：将RNA与RepeatMasker等资源中的TE坐标比较
  - 论文将≥60%重叠作为收录TE相关RNA的标准，通过筛选的模型被用于扩充GENCODE参考

**数据**：`tescape.v1.0.annotation.gtf.gz`，有83,193条`transcript`记录和91,012条`exon`记录
- 第2列是来源：`IsoQuant`是组装出的新转录本模型，`HAVANA`是GENCODE已经注释过的转录本，保留它们原有的编号
- 第3列是位点类型：`transcript`描述整条RNA的跨度，`exon`描述其中一个外显子
- 没有比对分数等属性值
- `gene_id`：这条RNA属于哪个基因，可以是GENCODE的`ENSG`编号，也可以是IsoQuant分配的`novel_gene_…`
- `transcript_id`：这条RNA是这个基因的哪一种转录本，同一个基因可以通过不同的剪接方式产生多种转录本
  - 例如`ENST00000316124.3`后缀接`Neu`，后缀由竖线分隔，分别为`Hep`、`Adi`和`Neu`（分别对应肝祖细胞、脂肪分化和神经分化相关组）
  
  例如`gene_id`为`ENSG00000232774.8`的记录，有两条转录本都属于这个基因

  | `transcript_id`                   | 外显子结构                                                                                 |
  | --------------------------------- | ------------------------------------------------------------------------------------------ |
  | `ENST00000229465.10\|Adi`         | GENCODE已注释的转录本，有5个外显子                                                         |
  | `transcript68494.chr14.nnic\|Hep` | IsoQuant发现的转录本，有4个外显子，跳过了上一条的第4个外显子<br>是已有基因的一种新剪接形式 |

  - 如果IsoQuant把转录本归到一个新预测的基因，才会为该基因分配`novel_gene_…`编号
- `exons`：对应transcript的外显子数
- `exon_number`：外显子编号，沿RNA的5′→3′方向排列，负链RNA的第1个外显子位于较大的基因组坐标一端
- `elements_in_event`：作者把转录本与RepeatMasker标注的重复片段做坐标交集，把命中的模型名作为该转录本的重复模型名，按竖线分隔
- `percentage_of_mes`：TEscape转录本的外显子和RepeatMasker标注的TE片段的重叠值——对每个外显子与rmsk记录重叠相加 除以这条RNA的外显子总长度
- `gene_type`、`transcript_type`：HAVANA条目对应的GENCODE基因和转录本类型，例如`lncRNA`
- `gene_name`、`transcript_name`：HAVANA条目对应的基因名和转录本名，例如`LINC02724`和`LINC02724-201`
- IsoQuant的`transcript_id`中还会看到`.nic`和`.nnic`（例如`transcript68494.chr14.nnic|Hep`），前者表示新模型使用了已有注释的内含子，后者可以表示含未注释内含子的模型，也用于新发现的单外显子模型

**合并方法**
- 先整理转录本结构：
  - 所有发布异构体都读入，包括`IsoQuant`和`HAVANA`、三个来源组以及单外显子和多外显子模型
  - 先在TEscape内部比较，再与已整理的SERVE结构比较。只有染色体、RNA方向、每个外显子的起点和终点全部相同，才记为同一个RNA结构；剪接链相同但5′或3′端不同、单外显子坐标有差异、坐标相同但方向相反，都分别保留
- 再逐对判断RNA与位点
  - 对每个`TEscape给出的RNA结构×我们的hERV位点`，取RNA所有`exon`覆盖的碱基，与我们该位点所有实际`exon`片段覆盖的碱基求交，同一个碱基只计一次，记录重叠bp、重叠bp÷RNA外显子总bp、重叠bp÷位点实际片段总bp，以及命中的`geneRegion`（internal、`ltr5`、`ltr3`或`ltr`）
  - 处理方式类似上面SERVE的，有一个转录本支持该位点即算作该位点被TEscape支持

#### 长读长数据转录本发现

##### try1

**用bambu发现转录本**：

| 参数设置                     | 用途                                                                     |
| ---------------------------- | ------------------------------------------------------------------------ |
| `discovery=TRUE, quant=TRUE` | 同时发现转录本并估计每个run的计数                                        |
| `stranded=TRUE`              | 沿用两套cDNA经pychopper或Lima定向、minimap2以`-uf`比对的前提             |
| `lowMemory=TRUE, ncore=2`    | 按染色体处理read class，首版用2核以控制内存峰值                          |
| `NDR=auto`                   | 使用当前bambu版本自动建议的新转录本筛选阈值                              |
| `min.txScore.singleExon=0`   | 打开新单外显子候选的报告<br>对solo LTR尤其重要，后续按read覆盖和端点核验 |
| `trackReads=FALSE`           | 降低全样本建模时的内存开销                                               |

- 输入是单个平台的所有BAM、GRCh38 primary FASTA和GENCODE v49 primary GTF
  - 为什么这步的gtf不合并我们的hERV gtf：bambu会将参考GTF中的转录本视为已知转录本，并利用其外显子结构进行剪接位点校正、新转录本发现和表达量估计

    例如，我们的一个hERV位点包含5′LTR、internal和3′LTR三个`exon`片段。如果将其作为一个已知转录本交给bambu，就可能把这些片段之间的空档错误地当成已知内含子
  - 为什么不把已知转录本注释合并进去：避免将我们希望通过长读长数据验证的转录结构提前作为已知结构输入
  - 不合并会不会影响hERV转录本的发现：bambu并不是只在GENCODE注释范围内寻找转录本，可以设置`discovery=TRUE`参数允许发现参考注释之外的新转录本、`min.txScore.singleExon=0`允许发现新的单外显子转录本（整条RNA转录本只有一个外显子，在基因组上对应一段连续的区间，不存在内含子及剪接连接，比如solo LTR的情况）
- 输出包括bambu扩展GTF、每个run的计数，以及`models_positive.gtf`（保留至少在一个run中获得正估计计数的已知或新模型，供后续筛查）

**把得到的转录本关联到hERV位点**：
- 输入是`models_positive.gtf`、两份位点GTF和GENCODE
- 输出：
  - `links.tsv`：每行对应一个`transcript_id × locus_id`
  - `linked_models.gtf`：达到门槛的模型的完整RNA结构
- **计算RNA实际外显子与位点`exon`的重叠**：把它们的位置取交集（不要求同链，因为反义转录本也在研究范围内），同时计算重叠长度占转录本外显子总长度的比例`fraction_of_model`和占hERV位点实际片段总长度的比例`fraction_of_locus`
  
  例如，一个hERV位点包含`[101,200]`和`[401,500]`两个片段，一个转录本包含`[181,250]`和`[391,420]`两个外显子。两处分别重叠20bp，合计40bp。转录本覆盖比例为40/100=40%，hERV位点覆盖比例为40/200=20%

  如果hERV位点完全落在转录本的内含子中，或者转录本只覆盖hERV位点不同片段之间的空档，都不算重叠
- **根据转录本与单个hERV位点的重叠长度筛选**：
  - 0bp：不建立关联
  - 1–29bp或RNA链方向不明确：记录到`links.tsv`，不进入后续BAM核验
  - ≥30bp且RNA链方向明确（bambu输出的GTF第7列`strand`为`+`或`-`）：将关联记录到`links.tsv`，将完整转录本写入`linked_models.gtf`，进入后续BAM核验

  采用绝对重叠长度而不是覆盖比例作为筛选条件，是为了避免排除那些只包含一小段hERV序列的长宿主转录本

  要求方向明确，是因为后续需要判断TSS、TES及剪接连接的方向；这里仍不要求RNA与hERV同链
  - 如果一个转录本命中多个hERV位点，就分别计算重叠长度。例如，一个转录本分别命中位点A的45bp和位点B的20bp，则`links.tsv`记录两条关联，但后续仅对其与位点A的关联进行BAM核验
- **比较转录方向**：根据bambu得到的RNA链方向和hERV GTF中记录的位点链方向，划分为同向`sense`/反向`antisense`/任意一方未知`unknown`

  正义和反义转录本均保留，后续判断RNA与GENCODE宿主基因的关系时，使用RNA的链方向
- **判断转录本是否连接hERV与宿主基因**：针对每一条转录本与hERV位点的关联，进一步判断该转录本的哪些外显子包含hERV序列，哪些外显子包含已知宿主基因的外显子序列
  - 判断单个RNA外显子是否含有hERV：首先计算该外显子与当前hERV位点所有实际片段的重叠长度，如果重叠≥30bp，就认为该外显子含有该hERV位点的序列
  - 判断单个RNA外显子是否含有宿主基因序列：查找与该RNA外显子同染色体、同RNA链的GENCODE exon，按GENCODE的`gene_id`分别计算重叠长度（同一个GENCODE基因的不同已知转录本可能包含相同的外显子，因此需要对其重叠区间取并集，避免重复计算）；从重叠区间中扣除与hERV位点片段重叠的部分，剩余长度≥30bp，才认为该RNA外显子含有这个宿主基因的外显子序列
    - 不同宿主基因分别判断，不将多个基因的重叠长度相加

    例如，一个RNA外显子为`[401,500]`，与GENCODE某基因的外显子重叠`[411,480]`（70bp），而当前hERV位点为`[451,500]`。扣除两者共同覆盖的`[451,480]`（30bp）后，还有40bp的宿主外显子序列，满足要求
  - 判断剪接连接：按RNA的5′→3′方向排列外显子，逐一检查相邻两个外显子之间的junction

    | 上游外显子                             | 下游外显子                                             | 判断结果                 |
    | -------------------------------------- | ------------------------------------------------------ | ------------------------ |
    | 含hERV序列                             | 不满足hERV重叠要求，但含宿主外显子序列                 | `herv_to_host_junctions` |
    | 不满足hERV重叠要求，但含宿主外显子序列 | 含hERV序列                                             | `host_to_herv_junctions` |
    | 含hERV序列                             | 含同一hERV位点的序列<br>不满足hERV和宿主外显子重叠要求 | 不标记上述两类连接       |
    | 不满足hERV重叠要求                     | 不满足hERV重叠要求                                     | 不标记上述两类连接       |

    例如，一个RNA包含`[101,200]`和`[401,500]`两个外显子，前者命中宿主基因，后者命中hERV：
    - RNA为正链时，转录方向为低坐标→高坐标，属于宿主→hERV。
    - RNA为负链时，转录方向为高坐标→低坐标，属于hERV→宿主

    如果满足条件的宿主基因有多个，则分别记录其`gene_id`
  - 不经过剪接的连接：除了上述junction，还单独记录两种情况
    - `same_exon_host_genes`：同一个RNA外显子既包含≥30bp的hERV序列，又包含≥30bp的位点之外的宿主外显子序列
    - `downstream_extension_genes`：在满足上一条件的基础上，该外显子覆盖的hERV序列还延伸至GENCODE宿主基因3′边界之外，即可能存在宿主基因的转录延伸
- 针对每一条转录本与hERV位点的关联，判断**该转录本的起始位置和终止位置与这个hERV位点的结构关系**
  - 确定转录本的5′和3′端点：如果bambu输出的转录本RNA链为+，那么5'端(TSS)是最小基因组坐标，3'端(TES)是最大基因组坐标
  - 判断端点位于hERV的哪个组成片段：分别将TSS、TES与当前hERV位点的所有实际`exon`区间进行比较，根据命中片段的`geneRegion`属性确定类别

    | 记录值     | 含义                             |
    | ---------- | -------------------------------- |
    | `ltr5`     | 位于5′侧翼LTR                    |
    | `internal` | 位于internal片段                 |
    | `ltr3`     | 位于3′侧翼LTR                    |
    | `ltr`      | 位于通用LTR片段，如solo LTR      |
    | `outside`  | 不位于该hERV位点的任何实际片段内 |
    | `unknown`  | RNA链方向未知，无法确定端点      |
    
    - 即使端点位于hERV的整体`gene`跨度内，只要没有落在实际`exon`片段内，也记为`outside`
    - 如果一个端点同时命中不同类型的片段，则同时记录这些类型，以逗号分隔
    - 仍然不要求同链
  - 计算TSS到当前hERV位点所包含LTR的最近距离：针对当前关联的hERV位点，提取其所有LTR片段（包括`ltr5`、`ltr3`和`ltr`），计算TSS与这些区间中最近碱基的距离，取最小值，记为`tss_to_ltr_bp`
    - 如果TSS在LTR中距离计为0
    - 如果该hERV位点没有LTR片段，则距离留空

**用SQANTI3检查结构和端点风险**：

| 参数                | 含义                                   |
| ------------------- | -------------------------------------- |
| `--isoforms`        | 输入上一阶段的`linked_models.gtf`      |
| `--refGTF`          | GENCODE v49 GTF                        |
| `--refFasta`        | GRCh38参考基因组FASTA                  |
| `--force_id_ignore` | 允许非PacBio标准`PB.X.Y`格式的转录本ID |
| `--skipORF`         | 不进行开放阅读框预测                   |
| `--report skip`     | 不生成可视化报告，仍输出QC结果表       |
| `--CAGE_peak`       | 可选，提供CAGE端点BED                  |
| `--polyA_peak`      | 可选，提供PolyASite端点BED             |
| `-t`                | 线程数                                 |
| `-o`                | 输出文件名前缀                         |
| `-d`                | 输出目录                               |

- 输入是`linked_models.gtf`、同版GENCODE和FASTA
- **判断转录本与GENCODE已有转录本的关系**：SQANTI3根据RNA外显子、剪接位点及剪接位点的组合，将候选转录本分为以下类型`structural_category`

  | 类型                             | 判断依据                                                             |
  | -------------------------------- | -------------------------------------------------------------------- |
  | `full-splice_match`（FSM）       | 与某个已知转录本的全部剪接junction一致，但5′、3′端点可以不同         |
  | `incomplete-splice_match`（ISM） | 剪接结构对应某个已知转录本的一部分                                   |
  | `novel_in_catalog`（NIC）        | 使用的剪接位点均已被注释，但形成了新的剪接组合                       |
  | `novel_not_in_catalog`（NNC）    | 至少包含一个未被注释的剪接位点                                       |
  | `genic`                          | 与已知基因的外显子和内含子区域重叠，但不属于上述剪接匹配类型         |
  | `genic_intron`                   | 位于已知基因的内含子区域                                             |
  | `antisense`                      | 与已知基因反向重叠，且没有对应的同链基因匹配<br>注意不是相对hERV位点 |
  | `intergenic`                     | 位于基因间区域                                                       |
  | `fusion`                         | 转录本的结构涉及多个已知基因                                         |

  例如，GENCODE中某个已知转录本由四个外显子A、B、C、D组成，假设不存在其他已知异构体

  | bambu得到的转录本 | 分类 | 原因                                    |
  | ----------------- | ---- | --------------------------------------- |
  | A→B→C→D           | FSM  | 所有junction一致                        |
  | B→C→D             | ISM  | 缺少5′端的外显子A                       |
  | A→C→D             | NIC  | 跳过B，但使用的供体和受体剪接位点均已知 |
  | A→新的外显子E→D   | NNC  | 使用了未被注释的剪接位点                |

  - 对于单外显子转录本，SQANTI3另外通过区间重叠判断其与已知转录本的关系。例如，与已知单外显子转录本重叠可以归为FSM，完全位于已知多外显子转录本的某个外显子内可以归为ISM
  - 进一步细分``subcategory`：
    - 对于FSM，还比较与已知转录本的5′和3′端点差异。两端差异均≤50bp时归为参考匹配，否则根据哪一端差异较大，标记为不同的5′端或3′端异构体
    - 对于ISM，根据缺少的是已知转录本的5′部分、3′部分、两端部分，还是存在内含子滞留，进行进一步分类
    - 对于NIC，区分由已知junction形成的新组合，以及由已知供体、受体位点形成的新junction
  - 对于我们的研究，不能仅保留FSM，也不能直接排除NIC、NNC和intergenic，因为我们研究的hERV相关转录本本身就可能没有被GENCODE完整收录
- **检查剪接位点是否为经典类型(canonical)**：对于每一个junction，SQANTI3根据参考基因组FASTA提取内含子两端的二核苷酸，按照RNA的5′→3′方向判断剪接类型
  
  | 5′供体端 | 3′受体端 | 判断          |
  | -------- | -------- | ------------- |
  | GT       | AG       | canonical     |
  | GC       | AG       | canonical     |
  | AT       | AC       | canonical     |
  | 其他组合 |          | non-canonical |

  - `all_canonical`：记录该转录本是否所有junction均为经典类型
  - `splice_site`：记录各junction具体的碱基组合
  - `junction_category`：这个供体与受体的组合是否已被GENCODE注释
  - `start_site_category`、`end_site_category`：3'/5'剪接位点是否分别被GENCODE注释

  是否为canonical剪接位点与是否为已知剪接位点是两个不同的判断，一个新发现的junction完全可以采用GT-AG的经典组合
- **检查反转录模板切换(RT switching, RTS)**：我们的两个长读长数据集均涉及cDNA测序，在反转录过程中，反转录酶可能由于RNA二级结构或重复序列，在合成cDNA时跳过RNA中的一段序列，导致最终得到的cDNA看起来像发生了剪接，但原始RNA实际上可能没有发生该剪接
  - `RTS_junction`：某个junction是否具有模板切换风险
  - `RTS_stage`：只要一个转录本中有至少一个junction存在上述风险，就标为`TRUE`
- **检查3′端是否可能来源于内部引物起始(internal priming)**：正常情况下，oligo(dT)引物应与成熟RNA的poly(A)尾结合，但如果RNA内部存在富含A的区域，引物也可能在那里结合，导致得到的cDNA具有错误的3′
  - 默认过滤规则将A比例≥60%的情况作为潜在内部引物起始风险
  - 目前我们的代码只记录A比例，并没有执行≥60%就排除的规则
- **利用已有数据检查转录本两端**：长读长数据构建出的转录本不一定是完整转录本，例如RNA降解可能导致5′端缺失，内部引物起始可能导致错误的3′端，因此还需要相对独立的端点证据
  
  这里利用CAGE数据检查5′端，CAGE主要用于识别带5′帽结构的RNA起始位置，我们可以使用之前下载的FANTOM5数据作为参考，通过`--CAGE_peak`传入BED文件
  
  针对每一个候选转录本，使用该转录本的5′端点，查找同染色体、同RNA链的CAGE peak
  - `within_CAGE_peak`：5′端是否落在某个CAGE peak内
  - `dist_to_CAGE_peak`：5′端与最近CAGE peak中心之间的距离，默认在10kb范围内查找。负值表示peak中心位于RNA起始位置上游，正值表示位于下游
  
  例如，一个转录本的5′端位于某个solo LTR内部，同时该位置存在同链CAGE peak，就增加了这个LTR相关转录本起始位置的可信度
- **利用PolyASite数据检查3′端**：PolyASite收集了通过3′端测序等技术检测到的RNA切割及加poly(A)的位置，通过`--polyA_peak`传入BED文件
  
  针对每一个候选转录本，使用该转录本的3′端点，与同染色体、同RNA链的PolyASite位点进行比较
  - `within_polyA_site`：3′端是否落在已知poly(A)位点区间内
  - `dist_to_polyA_site`：与最近的poly(A)位点之间的距离
- 输出：
  - `*_classification.txt`：每行是一个转录本，记录结构分类、宿主关系、剪接风险、端点证据等
  - `*_junctions.txt`：每行是一个转录本中的一个junction，查看具体哪个junction存在非经典剪接、RTS风险等
- 根据SQANTI3的`isoform`与bambu的`transcript_id`建立关联

  | 检查内容         | 加入结果表的字段                                         |
  | ---------------- | -------------------------------------------------------- |
  | 转录本分类       | `structural_category`、`subcategory`                     |
  | 匹配参考注释     | `associated_gene`、`associated_transcript`               |
  | 剪接风险         | `all_canonical`、`RTS_stage`                             |
  | 内部引物起始风险 | `perc_A_downstream_TTS`                                  |
  | 5′端证据         | `within_CAGE_peak`、`dist_to_CAGE_peak`                  |
  | 3′端证据         | `within_polyA_site`、`dist_to_polyA_site`、`polyA_motif` |

**BAM核验：回查原始BAM，验证reads对转录本的支持情况**。bambu得到的是基于长读长数据构建的转录本模型，这一步重新读取ONT和PacBio各样本的BAM，分别判断原始reads是否支持这些模型的hERV覆盖、剪接结构以及两端位置
- 对前面提到要进行BAM核验的转录本–位点关联，**提取每条关联中RNA外显子与hERV实际片段的交集区间**`overlap_blocks0`，将所有交集区间按染色体取并集 写成`audit_regions.bed`，然后利用BAM索引提取与这些区间重叠的比对记录

  ```sh
  samtools view -u -M -L audit_regions.bed -F 0xF04 -q 20 sample.bam
  ```

  | 参数       | 含义                                                                                            |
  | ---------- | ----------------------------------------------------------------------------------------------- |
  | `-u`       | 输出未压缩的BAM数据流，供Python直接读取                                                         |
  | `-M`       | 利用索引查询多个区域，避免同一条比对记录因命中多个查询区域而被重复读取                          |
  | `-L`       | 指定需要查询的BED区间                                                                           |
  | `-F 0xF04` | 排除具有指定FLAG的比对记录，例如未比对成功的reads、未通过质量控制的reads、已标记为重复的reads等 |
  | `-q 20`    | 排除MAPQ低于20的比对记录                                                                        |

- **对提取的reads进行筛选**
  - 保留MAPQ≥20（比对质量较高）且MAPQ≠255（255表示比对质量未知）的记录
  - 排除带有`SA`标签的记录：说明该read存在其他拆分比对片段（一条read的不同部分比对到了不同位置，比如read前半段比对到chr1，后半段比对到chr2）
  - 如果存在`NH`标签，要求`NH≤1`（排除多重比对）；若不存在该标签，则不根据这一项排除
  - read参与比对的query长度至少占其总长度的80%
- **判断read是否实际覆盖hERV位点**
  - 用CIGAR提取read实际覆盖的参考基因组区间

    | CIGAR操作 | 含义                           | 是否计入实际覆盖区间 |
    | --------- | ------------------------------ | -------------------- |
    | `M`       | 比对上参考序列，可能包含错配   | 是                   |
    | `=`       | 与参考序列完全匹配的碱基       | 是                   |
    | `X`       | 与参考序列发生错配的碱基       | 是                   |
    | `I`       | 相对于参考基因组的插入         | 否                   |
    | `D`       | 相对于参考基因组的缺失         | 否                   |
    | `N`       | 跳过的参考基因组区域，如内含子 | 否                   |
    | `S`、`H`  | 软截切、硬截切                 | 否                   |

  - 计算read与转录本、hERV位点的三方交集
    - 要求read与候选RNA转录本同染色体、同RNA链，但不要求read与hERV位点同链
    - 将read的实际覆盖区间与前面得到的RNA外显子和hERV片段交集再次取交集
    - 累计重叠≥30bp，认为该read能够支持这个RNA–hERV关联的区域覆盖，`n_cover_reads`加1
- **判断read是否支持转录本结构**
  - 多外显子转录本
    - 从read的CIGAR中提取所有`N`对应的区间，作为read的剪接junction
    - 从候选转录本的相邻外显子之间提取其junction
    - 要求read和候选转录本的junction数量完全相同
    - 按基因组坐标顺序逐一比较对应的junction，要求每个junction两侧的坐标差均满足以下条件：

      | 平台   | 每个junction单侧允许的最大坐标差 |
      | ------ | -------------------------------: |
      | ONT    |                              6bp |
      | PacBio |                              3bp |
    
    这里的结构支持仅表示完整剪接链匹配，不要求read的5′、3′端点也匹配
  - 单外显子转录本：由于没有junction，改用实际覆盖区间的双向覆盖率判断
    - 要求read的CIGAR中没有`N`
    - 计算read实际覆盖区间与候选RNA外显子的交集长度
    - 要求两个方向的覆盖率均≥80%（交集长度/read实际覆盖长度、交集长度/RNA外显子长度
- **判断read是否支持转录本的5′3′端**
  - 根据read的RNA方向，从实际覆盖区间中确定5′端和3′端
  - 分别计算read端点与候选RNA对应端点的绝对距离
  - 每个端点允许的最大距离均为50bp

  | 字段                | 计数条件                        |
  | ------------------- | ------------------------------- |
  | `n_5p_reads`        | 5′端相差≤50bp                   |
  | `n_3p_reads`        | 3′端相差≤50bp                   |
  | `n_both_ends_reads` | 同一条read的两个端点均相差≤50bp |
- **判断同一read是否覆盖hERV的三个组成片段**：对于已经通过结构检查的read，分别计算其在当前hERV位点三个组成区域的实际覆盖长度，即read、RNA外显子与对应`geneRegion`片段的三方交集，要求同一条read同时满足`ltr5覆盖`、`internal覆盖`、`ltr3覆盖`≥20bp
  - 满足条件时，`n_three_region_reads`加1
  - 注：必须是同一条read覆盖三个区域；没有要求该read同时通过5′、3′端点检查；不检查三个区域的排列顺序（不排除反义reads）
- **处理一条read支持多个转录本的情况**：由于不同候选转录本可能具有相同的剪接链，一条read可能同时满足多个转录本的结构检查条件
  - 对每条RNA–hERV关联独立判断
  - 如果一条read同时满足两个候选转录本的检查条件，则两个转录本的对应支持计数均加1，不强制将read分配给其中一个
  - 在逐read结果表中记录该read支持的不同`transcript_id`数量`compatible_models`，以及同时满足两端检查的转录本数量`end_compatible_models`
- **根据reads和供体数量划分证据等级**：先分别统计各样本（run）中的支持read数量，然后按RNA–hERV关联进行汇总
  - `n_structure_runs`：至少有一条结构支持read的run数量
  - `n_both_ends_runs`：至少有一条同时支持结构和两端的read的run数量
  - `n_known_donors_both_ends`：贡献了上述两端支持reads的已知供体数量（同一个供体的多个run只算一个供体，我们这里应该没有这种情况）

  | 等级                   | 判断条件                                                      |
  | ---------------------- | ------------------------------------------------------------- |
  | `below_overlap_cutoff` | RNA与位点重叠不足30bp，未进入BAM核验                          |
  | `unknown_rna_strand`   | RNA链方向未知，未进入BAM核验                                  |
  | `model_overlap_only`   | 转录本与位点有重叠，但没有符合区域覆盖条件的read              |
  | `region_coverage_only` | 有read实际覆盖该位点，但没有read通过结构检查                  |
  | `structure_supported`  | 至少有一条结构支持read，但没有read同时支持两个端点            |
  | `ends_supported`       | 有1–2条read同时支持结构和两端                                 |
  | `multiple_reads_ends`  | 有≥3条read同时支持结构和两端，但已知供体数不足2               |
  | `replicated_ends`      | 有≥3条read同时支持结构和两端，且至少来自2个已知供体的支持证据 |

- 输出：

  | 文件                        | 每行代表什么                       | 主要内容                                                  |
  | --------------------------- | ---------------------------------- | --------------------------------------------------------- |
  | `structural_reads.tsv.gz`   | 一条结构支持read与一条RNA–hERV关联 | read ID、MAPQ、实际端点、junction、覆盖长度、兼容模型数等 |
  | `support_by_run.tsv`        | 一个run中的一条RNA–hERV关联        | 区域覆盖、结构支持、两端支持等read计数                    |
  | `link_support.tsv`          | 一条RNA–hERV关联                   | 所有样本的汇总计数、供体数量、证据等级及SQANTI3结果       |
  | `locus_support.tsv`         | 一个hERV位点                       | 有关联、结构支持、两端支持和供体重复支持的转录本数量      |
  | `read_supported_models.gtf` | 至少有一条结构支持read的转录本模型 | 保留该转录本的完整外显子结构                              |

**对照两个平台，并解释转录本结构**：
- 筛选用于双平台比较的转录本
  - 分别读取ONT和PacBio的`link_support.tsv`，仅保留`n_structure_reads>0`的关联，即各自至少具有一条原始read支持其转录本结构
  - 要求两个平台的转录本关联同一个hERV locus_id、位于同一染色体、RNA链方向相同
- 判断两个平台的结构是否一致
  - 多外显子转录本：要求两个平台构建的转录本具有完全相同的junction数量及每个junction的两侧坐标
  - 单外显子转录本：计算两个平台转录本外显子的交集，要求交集分别占两个转录本长度的至少80%，即双向覆盖率均≥80%
- 判断两个平台的端点是否一致
  - 对于已经通过结构比较的转录本，分别计算两个平台模型的5′端和3′端坐标差异

  | 条件                  | `agreement`          |
  | --------------------- | -------------------- |
  | 两端的差异均≤50bp     | `similar_model_ends` |
  | 至少有一端的差异>50bp | `structure_only`     |
  
  - 如果一个ONT转录本与多个PacBio转录本满足上述条件，则全部保留，不强制进行一对一匹配
  - 输出`cross_platform.tsv`，同时记录两个平台各自的结构支持read数和两端支持read数
- 结合前面结果判断转录本可能的来源
  - **LTR起始并接入宿主基因的转录本**
    - tss_region为`ltr5`、`ltr3`或`ltr`
    - 在RNA下游存在`herv_to_host_junctions`记录
    - 查看具体junction对应的外显子，确定是否由LTR相关的外显子连接到GENCODE宿主外显子
    - 结合原始read的剪接结构、5′端支持及同链CAGE证据，判断LTR相关转录起始的可信度
  - **宿主基因接入hERV的转录本**
    - 存在`host_to_herv_junctions`记录
    - 根据RNA的转录方向，查看含hERV序列的外显子位于转录本内部还是末端
    - 检查原始read是否支持这一宿主外显子与hERV相关外显子之间的junction
  - **宿主基因3′端转录延伸**
    - 存在`downstream_extension_genes`记录，即同一个RNA外显子同时含有宿主外显子和hERV序列，且hERV覆盖延伸至宿主基因3′边界之外
    - 检查read是否连续覆盖宿主基因边界及下游hERV区域，而不是仅在模型坐标上形成这种关系
    - 比较RNA上游剪接结构与宿主基因已有转录本的关系
  - **局部hERV相关RNA**
    - RNA为单外显子，或其外显子主要位于solo LTR、局部internal等区域
    - 结合`fraction_of_model`判断RNA中有多少序列属于当前hERV位点；目前没有为“主要位于”设置固定比例阈值
    - 结合SQANTI3的结构分类、端点证据及GENCODE宿主关系，判断是可能的独立RNA，还是未成熟RNA、内含子滞留等其他情况
  - **覆盖hERV三个组成片段的RNA**
    - `n_three_region_reads`>0
    - 结合`strand_relation`，判断RNA为正义还是反义转录
    - 根据read明细检查同一条read对三个组成区域以及模型两端的支持情况





#### 命名和整合

命名统一到同一层级（比如id都只包含LTR种类不包括hERV家族），都用一种形式（不要telescope的用原名 新增的用自己的名字），对应其它注释表的什么位点







### 文献阅读

[Genome-wide analysis of common structural variants in Alzheimer's disease identifies a risk-associated regulatory CCG repeat in FAM193B](https://www.nature.com/articles/s41593-026-02481-z)
- 长读长测的SV，与HERV可比较下位置；此外里面单细胞数据，有没有好用的

[Rare and common genetic variants shape single-cell immune gene expression](https://www.nature.com/articles/s41586-026-10721-2) \| [Genetic variants shape single-cell chromatin accessibility and disease risk](https://www.nature.com/articles/s41586-026-11173-4)
- 同样TenK10K, 免疫单细胞caQTL。 TenK10K这批一期论文发出来前至少两年吧，数据就已经在相关网站公布、大家就已经在用了。上述两篇论文是我们组要多关注的，相关数据可用于单细胞调控网络迁移学习、虚拟细胞等各位在做的方向

[Reconstructing developmental and disease progression with sample-level embeddings](https://www.cell.com/cell/fulltext/S0092-8674(26)01268-7)
- scSLIDE方法是否可参考：通过量化不同样本的细胞在高维细胞状态空间中的分布，将单细胞数据转化为能够直接比较的样本表征

#### Lifespan single-cell transcriptomic atlas of the human prefrontal cortex

[原文链接](https://www.nature.com/articles/s41586-026-10271-7)

过去的脑单细胞研究经常集中在某个年龄段，例如胎儿发育、成年或老年，也有很多研究直接比较患者和对照。这样容易留下一个问题：疾病中观察到的表达变化，有多少属于疾病本身，有多少属于正常发育或衰老？
- 作者选择背外侧前额叶皮层(DLPFC)，建立跨生命周期的正常参考。这个脑区参与认知控制等高级功能，而且发育持续时间长，也容易受到衰老影响

**研究数据**：主队列来自PsychAD统一处理的数据，公共队列分别用于独立验证和补充早期发育阶段

| 数据             | 样本与规模                                                      | 在本文中的用途                                  |
| ---------------- | --------------------------------------------------------------- | ----------------------------------------------- |
| 主研究队列       | 284名正常供体，0–97岁；1,307,674个细胞核；DLPFC                 | 建立正常生命周期图谱                            |
| 公共验证队列     | 306名供体，孕22周至101岁；2,039,078个细胞核；来自3项研究        | 验证年龄相关表达变化和连续轨迹                  |
| 拟时序整合队列   | 主队列与Herring等人的发育数据整合；311名供体、1,454,617个细胞核 | 补充胎儿等早期状态，分析细胞谱系                |
| Visium空间转录组 | 10名成年供体，33–62岁；每人3张切片，共30张                      | 检查基因模块的皮层分层和灰白质分布              |
| RNAscope         | 8名不同年龄供体                                                 | 验证SST阳性抑制性神经元和少突胶质细胞的组成变化 |
| GWAS             | 24种精神、神经及其他性状                                        | 为基因模块提供疾病遗传关联信息                  |
| 调控和互作资源   | CollecTRI、STRING及外部SCENIC+结果                              | 推断候选转录调控因子及相关网络                  |

细胞分类：
- 8个大类：兴奋性神经元、抑制性神经元、星形胶质细胞、免疫细胞、血管壁细胞、内皮细胞、少突胶质细胞、OPC
- 27个subclasses（部分统计分析因EN_L5_ET细胞核数量较少而排除它）
- 65个subtypes

| 分析年龄组           | 年龄范围                                                        | 主队列供体数 |
| -------------------- | --------------------------------------------------------------- | -----------: |
| Development          | 0–19岁，合并婴儿(infancy)、儿童(childhood)和青少年(adolescence) |           53 |
| Young adulthood(YA)  | 20–39岁                                                         |           54 |
| Middle adulthood(MA) | 40–59岁                                                         |           95 |
| Late adulthood(LA)   | ≥60岁                                                           |           82 |

先介绍一些缩写：
- aDEGs：表达与真实年龄显著相关的基因
- traDEGs：表达沿细胞拟时序显著变化的基因
- Lifespan trajectory：根据供体年龄拟合出的表达曲线（Fig.2）
- Pseudotime：根据细胞转录状态排列出的相对顺序（Fig.3–5）
- MAGMA：判断一个基因集合是否富集GWAS关联信号
- scDRS：判断一个细胞是否较多表达某种性状相关基因
- TF activity：根据靶基因表达推断的调控活性，不能直接等同于TF自身表达量

**Fig.1：建立图谱，并发现生命周期中的三个转录变化阶段**

![AD_1](/upload/md-image/other/AD_1.webp){:width="800px" height="800px"}

- 1a：数据获得与处理
  - 从冷冻组织中分离细胞核，通过FANS分选
  - 对不同供体的细胞核进行hashing标记，混样开展10x单核RNA测序
  - 用STARsolo比对和计数
  - 用cellSNP、Vireo及基因型一致性检查，将细胞核归回对应供体
  - 用CellBender处理环境RNA，用Scrublet识别双细胞，并进行表达量、基因数和线粒体比例等质控
  - 保留1,307,674个细胞核，并继承PsychAD参考图谱的分类标签
  - 对本研究子集重新计算：选择6,000个高变基因，经过PCA、相关技术因素回归、Harmony来源校正和邻居图构建右侧的UMAP
- 1b：四条分析路线
  - 根据供体的细胞核计数，分析细胞组成
  - 根据供体级pseudobulk，分析年龄相关表达及连续年龄曲线
  - 根据谱系内单细胞表达，重建拟时序及动态模块
  - 根据供体死亡时间，重建24小时表达节律
- 1c：年龄解释了多少基因表达差异
  - 输入是每个年龄组、每个细胞亚类的pseudobulk表达矩阵
  - 对每个基因拟合 $$\mathrm{Expression}\sim\mathrm{Age}+\mathrm{Covariates}$$，协变量包括性别、PMI及表达质量指标等
  - 横轴是细胞亚类，不同颜色对应四个年龄组，色块高度代表该年龄组中，年龄对基因表达变异的平均解释比例
  - 年龄在发育期解释的表达差异最多，晚年其次
- 1d：不同年龄段的细胞组成有什么变化
  - 各年龄段中，不同亚类的细胞核占全部细胞核的比例
  - 早期不同年龄段之间的组成差异较明显
- 1e：哪个年龄阶段的细胞组成最受年龄影响
  - 输入变为供体×细胞亚类的细胞核计数矩阵
  - 使用crumblr处理组成计数及其不确定性，再通过variancePartition估计 $$\mathrm{Abundance}\sim\log_2(\mathrm{Age}+1)+\mathrm{Covariates}$$，模型中的协变量主要是性别、PMI和样本来源
    - Abundance在这里表示细胞亚类的相对丰度，不过是经过了统计转换之后的，不是直接的百分比
  - 横轴是四个年龄组，纵轴是年龄对亚类丰度差异的解释比例，每个年龄组的分布汇总了26个亚类的结果
    - 解释比例：即使属于同一个年龄组，不同供体的IN_SST相对丰度也会不同，这些差异有多少与该组内部的年龄差异有关
  - 发育期的组成变化最明显，成年后明显减弱
- 1f：哪些亚类增加，哪些减少
  - 在每个年龄组内分别用crumblr拟合上述模型，提取年龄项的效应系数
  - 行是年龄组，列是细胞亚类；红色表示随年龄增加，相对丰度上升，蓝色下降；颜色深浅表示效应大小；“*”与“#”区分名义显著和FDR校正后显著
  - 检验的是某年龄组内部的连续年龄效应。例如，晚年组的结果描述≥60岁供体内部的变化，不是简单比较晚年组与青年组的平均比例
  - 早期变化覆盖多个亚类；晚年仍存在IN_SST、OPC等特定亚类的变化
- 1g：如何用组织实验验证细胞组成变化
  - 使用RNAscope原位杂交，在独立组织切片中检测SST（标记SST阳性抑制性神经元）、GPR37（标记少突胶质细胞）、DAPI（标记细胞核）
  - 随着年龄增加，DLPFC中SST阳性抑制性神经元的相对比例下降，而GPR37阳性少突胶质细胞的相对比例上升
- 1h：各阶段有多少基因随年龄变化
  - 在四个年龄组、26个亚类内，用dreamlet拟合 $$\mathrm{Expression}\sim\mathrm{Age}+\mathrm{Covariates}$$，随后在每个年龄组内，对全部基因–亚类检验进行研究范围的多重校正，以FDR<0.05筛选aDEGs
  - 横轴是细胞亚类，红柱表示年龄系数为正的aDEGs，蓝色为负
  - 主图重点展示发育期和晚年，因为青年及中年检出的aDEGs很少（发育期8,223个，青年期27个，中年期1个，晚年735个）
  - 发育期的aDEGs主要来自神经元，晚年的aDEGs更多来自胶质细胞
- 1i：这些年龄相关基因涉及什么功能
  - 将各亚类的上调、下调aDEGs分别输入enrichR，使用GO Biological Process功能集合进行富集分析。检查某组aDEGs与某个GO功能条目的重叠，是否超过随机情况下的预期，统计方法是Fisher精确检验，并进行多重校正。这张主图主要展示发育期结果
  - 横轴是细胞亚类，纵轴是GO条目，点的大小表示命中该条目的基因数量，点的颜色表示富集显著性，条目文字的颜色区分来自上调还是下调基因集合
  - 随年龄下降的神经元基因富集于轴突导向、神经元分化和突触相关过程：发育过程中，部分早期神经发育程序逐渐降低表达需求
- 1j：年龄相关基因是否与疾病遗传风险有关
  - 输入包括：各亚类上调或下调的aDEG集合、不同性状的GWAS汇总统计、用于估计LD的参考数据
  - 使用MAGMA：将SNP关联信号汇总为基因层面的关联统计，汇总时考虑SNP间的LD，检验某组aDEGs的GWAS关联是否整体强于其他基因
    - 定义的基因窗口为上游35kb、下游10kb，LD参考使用1000 Genomes欧洲人群
  - 横轴是细胞亚类，纵轴是性状，上下两部分分别对应上调和下调aDEGs，颜色表示MAGMA富集显著性，“#”表示通过FDR校正
  - 部分发育期下降的神经元程序富集精神分裂症、抑郁等性状的遗传关联

![AD_2](/upload/md-image/other/AD_2.webp){:width="800px" height="800px"}

- 2a：作者怎样从表达矩阵得到10类曲线
  - 输入是26个亚类的供体级pseudobulk，共334,689个基因–亚类组合
  - 比较12种模型：线性年龄模型、年龄的2–6阶多项式、对数年龄模型、对数年龄的2–6阶多项式。每个模型均包含协变量，模型比较使用BIC（贝叶斯信息准则，同时考虑拟合程度和参数数量，防止模型精度过高造成的模型复杂度过高），它同时考虑拟合程度与模型复杂度
  - 最终统一采用：$$E=\beta_0+\beta_1P_1(z)+\beta_2P_2(z)+\boldsymbol{\gamma}^{\mathsf T}\mathbf C+\varepsilon$$，$$z=\log_2(\mathrm{Age}+1)$$

    | 符号                                 | 含义                                                                                                                                                                     |
    | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
    | $$E$$                                | 某个供体在指定细胞亚类中的基因pseudobulk表达量。                                                                                                                         |
    | $$z=\log_2(\mathrm{Age}+1)$$         | 对真实年龄做对数转换。同样增加1岁，低龄时的$$z$$变化更大。加1使0岁也能代入。                                                                                             |
    | $$P_1(z)$$、$$P_2(z)$$               | 根据$$z$$构造的一阶和二阶正交多项式项。可以直观地把它们理解为**描述整体升降的成分**和**允许曲线弯曲的成分**。                                                            |
    | $$\beta_1$$、$$\beta_2$$             | 上述两个年龄项的权重。它们共同决定年龄曲线的形状。                                                                                                                       |
    | $$\beta_0$$                          | 截距，表示其他模型项都取零时的基准表达水平。由于年龄项经过了正交多项式变换，不能直接把它读作0岁时的表达。                                                                |
    | $$\mathbf C$$、$$\boldsymbol\gamma$$ | $$\mathbf C$$是协变量，如性别、死亡后间隔和样本来源，$$\boldsymbol\gamma$$是各协变量对应的回归系数。$$\boldsymbol\gamma^\mathsf T\mathbf C$$就是把这些因素的贡献加起来。 |
    | $$\varepsilon$$                      | 残差，即某个供体的实际表达与模型拟合值之间的差。                                                                                                                         |
    
  - 从全部334,689个`基因×细胞亚类`中提取两个年龄系数（$$\beta_1$$、$$\beta_2$$），对这两个系数做k-means聚类，选择10个cluster，再保留全局FDR<0.05（基因在某细胞亚类中是否显著随年龄变化）的135,120个组合开展后续分析
- 2b：10条代表曲线怎样画出来
  - 对每个cluster，作者分别计算两个年龄系数的平均值，再代入年龄设计矩阵 $$\widehat T_k(a)=\overline{\beta}_{1,k}P_1\!\left[\log_2(a+1)\right]+\overline{\beta}_{2,k}P_2\!\left[\log_2(a+1)\right]$$
  - 每条黑线是该cluster平均年龄效应对应的预测曲线，横轴是真实年龄，纵轴是模型预测的相对表达趋势，负值表示相对趋势低于参考水平，每个小图对应一种生命周期变化形状
  - 例如：
    - Trajectory2：早期下降明显，随后趋于平缓
    - Trajectory5、10：分别表现较持续的下降和上升
    - Trajectory4、9：生命周期中出现方向转换
- 2c：发育期aDEGs主要属于哪些曲线
  - 把发育期筛出的aDEGs，与Fig.2的轨迹分类进行对应，统计它们落入各trajectory的数量，并按细胞class分色
  - 每条横柱对应一个trajectory，柱长表示aDEG数量，色块表示这些组合来自哪些细胞class，trajectory名称的红蓝颜色表示发育期的上升或下降方向
  - 发育期神经元aDEGs大量进入Trajectory2和7
- 2d：Trajectory2包含哪些生物学程序
  - 按细胞亚类整理Trajectory2中的基因，分别开展GO富集
  - 点的大小表示命中基因数，颜色表示校正后的富集显著性
  - 神经元中的Trajectory2基因富集于：突触传递、谷氨酸信号、轴突导向、神经系统发育（包含一批早期神经发育与突触相关程序）
- 2e：Trajectory2为什么与精神疾病相关
  - 对发育期aDEGs按trajectory和亚类组织后进行MAGMA分析，这里重点展示Trajectory2
  - 横轴是细胞亚类，纵轴是性状，颜色表示遗传富集显著性
  - 部分神经元亚类中的Trajectory2基因富集精神分裂症、双相障碍、教育年限等性状的GWAS信号
  - Fig.2b、d、e可以连起来解释：一批神经元基因在早期下降，这些基因参与突触和神经发育，同时富集部分精神疾病的遗传关联
- 2f：晚年aDEGs主要属于哪些曲线
  - 分析方法与Fig.2c相同，但输入换成晚年aDEGs
  - 晚年aDEGs更多分布在Trajectory3–5和8–10
  - 说明晚年变化包括不同类型：持续贯穿生命周期的变化，早期和晚年变化程度不同的曲线，生命周期中发生方向转换的曲线
- 2g：晚年相关轨迹富集哪些性状
  - 对晚年aDEGs按trajectory和亚类分组，开展MAGMA分析
  - 纵轴是Traits：Longevity寿命（长寿）、HDL cholesterol高密度脂蛋白胆固醇、CAD冠状动脉疾病、IBD炎症性肠病、RA类风湿关节炎、Stroke脑卒中、AD阿尔茨海默病
- 2h：Trajectory10上升的具体功能是什么
  - 对Trajectory10中的基因进行亚类层面的GO富集
  - 图中涉及星形胶质细胞、OPC、小胶质细胞及部分血管相关细胞，富集功能包括：干扰素反应、抗原加工与呈递、免疫应答、部分离子和应激相关过程
- 2i：这些年龄曲线能否在另一批数据中重复
  - 对发现队列中显著的基因–亚类组合：提取发现队列估计的年龄系数，代入验证供体的年龄，生成预测表达趋势，比较预测值与验证数据中的观察表达
  - 黑色表示发现队列中的表现，灰色表示独立验证队列中的表现，R<sup>2</sup>是Pearson相关系数的平方；lifespan指“全生命周期”，discovery和replication分别指“发现队列”和“独立验证队列”
  - Trajectory5和10的重复性较好，Trajectory1较弱
- 2j：重复性为何与细胞特异性有关
  - 为每条trajectory计算：housekeeping基因所占比例，基因细胞特异性tau分数的中位数，housekeeping基因的富集显著性
  - tau分数：一个基因在不同细胞亚类中表达得是否均匀，还是主要集中在某一亚类。接近0表示表达较广泛，接近1表示集中于特定细胞亚类
  - 每个点是一条trajectory，横轴是housekeeping基因比例，纵轴是tau中位数，点大小表示基因数量，点颜色表示housekeeping富集显著性
  - Trajectory1包含较多housekeeping基因，细胞特异性较低，重复性也较弱；Trajectory5、10等更具有细胞特异性的程序重复性较好

ExtendedDataFig.2：同一基因在不同亚类中的年龄效应是否一致
- 将各亚类的年龄效应值和标准误输入mashr。mashr通过经验贝叶斯学习亚类之间的共享结构，改善效应估计，避免仅根据“一个亚类显著、另一个不显著”就判断两者不同
- P<sub>E</sub>：兴奋性神经元内的共享程度，I是抑制性神经元，G是胶质细胞

![AD_7](/upload/md-image/other/AD_7.webp){:width="800px" height="800px"}

| 子图 | 输入与分析方法                                                             | 怎样解释                                                         |
| ---- | -------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| a    | 用示意曲线说明异质年龄效应与一致年龄效应，并对应低、高共享概率             | 是概念示意图，说明“共享”指什么                                   |
| b    | 将兴奋性神经元基因的P<sub>E</sub>按0–1分成10个区间，统计各年龄组的基因数量 | 比较年龄效应一致的基因在不同阶段有多少                           |
| c    | 展示晚年KCNH4和PARP2在9个兴奋性亚类中的年龄效应及不确定性                  | KCNH4在亚类间差异较大；PARP2表现较一致每个亚类贡献一个效应估计   |
| d    | 对各年龄组纳入的基因计算平均P<sub>E</sub>，展示标准误                      | 成年期整体高于发育期，但青年到中年存在波动，不是严格单调增加     |
| e    | 对P<sub>E</sub>/P<sub>G</sub>/P<sub>I</sub>\>0.9的高共享基因做GO富集       | 说明共同年龄反应涉及哪些功能，例如DNA修复、RNA处理及免疫相关过程 |
| f    | 从兴奋性神经元高共享基因中筛选STRING高置信度关联网络，再展示各亚类年龄效应 | DNA修复、RNA转录和剪接相关网络在多个亚类中出现相似年龄效应       |
| g    | 对抑制性神经元进行同类分析                                                 | 展示RNA剪接、蛋白酶体、核糖体等相关网络                          |
| h    | 对胶质细胞进行同类分析                                                     | 展示细胞凋亡、免疫监视及RNA剪接相关网络                          |

- 成年期，尤其晚年的兴奋性神经元亚类，共享更多年龄相关表达反应

fig3-5共用的拟时序流程：
- 将本研究与公开早期发育数据整合，形成311名供体、1,454,617个细胞核的数据，用于补足胎儿及早期状态
- 构建细胞低维表示：选择谱系内细胞和6,000个高变基因，经过PCA后计算UMAT。UMAT限制邻居选择于相邻发育阶段，帮助组织阶段之间的细胞状态
- 构建轨迹：在UMAT表示上使用Monocle3建立细胞连接图，提取发育节点到成熟亚类或亚型节点的路径
- 寻找动态图相关基因：使用修改后的`graph_test()`和Moran’s I，并纳入性别、batch、PMI和`log_n_genes`等协变量。筛选条件为调整后P<0.05且Moran’s I≥0.05
  - Moran’s I在这里检查：表达是否在细胞图上呈现有组织的变化
- 构建metacells：确定拟时序后，沿轨迹滑动窗口平均相邻细胞的表达，生成每条轨迹500个metacells，以减小表达稀疏性和局部噪声
- 划分模块：对平滑后的表达曲线进行k-means聚类，得到traDEG模块
- 下游分析：
  - scDRS：将GWAS经MAGMA得到的基因关联信息作为权重，计算每个细胞对性状相关基因程序的表达评分
  - TF与网络：用decoupleR的ULM结合CollecTRI的TF–靶基因关系推断候选TF，再与模块基因一起构建STRING关联网络，以网络连通性筛选候选调控因子
  - 空间验证：使用10名33–62岁成年供体、30张Visium切片；用模块基因的PC1概括每个spot的表达，并在BayesSpace划分的9个空间区域中汇总

![AD_3](/upload/md-image/other/AD_3.webp){:width="800px" height="800px"}

- 3a：如何识别两类星形胶质细胞
  - 上图按亚型着色，下图按发育或年龄阶段着色
  - 随后结合GFAP、SLC1A2等marker及已知细胞特征，区分**纤维型星形胶质细胞(FA, fibrous astrocytes)**和**原浆型星形胶质细胞(PA, protoplasmic astrocytes)**
- 3b：两条拟时序怎样得到
  - 点代表细胞，颜色表示拟时序，线条表示选择的图路径
- 3c：PA和FA的成熟过程怎样与真实年龄对应
  - 将细胞的拟时序与其供体真实年龄对应，概括两类细胞的年龄–拟时序关系
  - 横轴是真实年龄，纵轴是拟时序，两条线分别概括PA和FA
  - PA的成熟过程晚于FA
- 3d：疾病相关表达评分怎样沿状态变化
  - 先计算每个星形胶质细胞的scDRS，再分别沿PA和FA轨迹汇总和平滑
  - 每一行是一种性状，背景颜色表示标准化疾病相关表达评分，曲线概括其沿拟时序的变化，PA、FA分支从中间向两侧展开
  - PA的偏头痛相关评分高于FA，尤其在较成熟状态：PA较多表达偏头痛遗传关联基因所构成的程序
- 3e：827个动态基因如何变成6个模块
  - 用前述Moran’s I筛选得到827个traDEGs，沿两条轨迹构建metacells，用自然样条平滑基因表达，将基因表达缩放至0–1，根据缩放后的表达曲线进行k-means，展示模块趋势
  - 模块包括：

    | 模块                       | 中文含义            | 基因表达模式                                                                                |
    | -------------------------- | ------------------- | ------------------------------------------------------------------------------------------- |
    | **Dev**                    | 发育模块            | 在PA和FA的发育早期表达较高，随后降低，主要反映早期发育程序                                  |
    | **Dev–mat**                | 发育—成熟模块       | 在发育向成熟过渡的过程中表达较高，之后降低；表达高峰比Dev延续得更晚                         |
    | **PA-specific whole**      | PA全轨迹特异模块    | 在PA轨迹中整体表达较高，在FA中较低主要体现PA与FA的类型差异，whole强调这种差异覆盖整条PA轨迹 |
    | **Mat–ageing**             | 成熟—衰老模块       | 早期表达较低，进入成熟及衰老状态后较高，反映两类星形胶质细胞较晚阶段的共同程序              |
    | **FA-specific mat–ageing** | FA成熟—衰老特异模块 | 在FA轨迹中高于PA，主要在成熟及较晚状态表达，曲线在中段达到较高水平后有所下降                |
    | **Ageing**                 | 衰老模块            | 前期表达较低，在PA和FA的拟时序末端升高，主要反映晚期衰老相关程序                            |

  - 每个小图中的两条线概括PA和FA在同一模块中的表达趋势：两条线变化相似，说明两类细胞具有共同阶段程序；仅一类明显较高，说明存在类别相关程序
- 3f：哪些模块与疾病遗传信号相关
  - 作者将6个模块分别作为基因集，使用MAGMA分析24种性状
  - 横轴是模块，纵轴是性状，颜色是遗传富集显著性
  - 发育模块与部分精神疾病、教育年限相关，PA相关模块富集精神分裂症、偏头痛信号，衰老模块涉及部分神经系统及免疫性状
- 3g：模块功能与候选调控因子怎样得到
  - TF推断先使用decoupleR和CollecTRI，再结合STRING网络。作者优先考虑位于≥5个节点连通分量中、且degree≥3的TF
    - Comp：连通分量的节点数。这个TF所在的连通子网络一共有多少个节点，包括TF自身和其他基因
    - Degree：节点的度，即直接连接数。这个TF与多少个节点直接相连
    - Source of TF：TF的纳入来源
      - Included only：该TF编码基因本身就在对应的traDEG模块中，即其表达沿拟时序显著变化
      - Inferred only：通过decoupleR结合CollecTRI中的TF–靶基因关系，依据模块基因的表达推断出该TF具有调控活性，但它自身不属于该模块
      - Both：同时满足上述两种情况
  - 下半部分是模块GO富集，上半部分是候选TF及其网络属性；圆点对应GO条目，圆点大小对应命中基因数，圆点颜色对应富集显著性，方块对应TF，相关标记说明其来源及网络属性
  - 发育模块：神经系统发育、轴突形成等。FA相关模块：记忆、淀粉样纤维形成的负调控等。衰老模块：细胞因子反应、大分子合成等
- 3h：这些模块在组织中位于哪里
  - 把每个模块的基因带入独立Visium数据，用PC1形成每个spot的模块综合表达分数
  - 左下：代表性切片的空间区域标注
    - 这是一张真实脑组织切片，每个彩色点代表一个Visium的spot，即空间测量位置。一个spot可能包含多个细胞的RNA
    - 用BayesSpace将spot划分为9个空间区域，再标注它们主要对应的解剖位置。例如`D1–L1`的D1是空间区域编号，L1表示主要对应皮层第1层；`D3–L2`、`D5–L3`等分别对应其他皮层层次；`D9–WM`、`D6–WM`对应白质区域
    - 这里的颜色只用于区分区域，没有表达高低的含义
  - 左上：不同空间区域中的标准化模块分数
    - 每一行是一个基因模块，如`PA-spec whole`或`FA-spec mat-ageing`；每一列是一个空间区域，与左下的区域标签对应；绿色分数较高，紫色低；方块大小是该区域用于计算的spot数量，越大表示spot越多
    - 这里的“模块分数”不是直接把基因表达量相加。作者先用PCA将一个模块中多个基因的表达概括为PC1分数；再在每张切片内按空间区域取平均、跨切片汇总，最后对每个模块在9个区域中的平均分数做Z-score标准化
    - 读图时沿着同一行横向比较：例如`PA-spec whole`这一行，在L3–L6相关区域呈绿色，尤其L5较明显，说明这个模块在这些皮层区域的表达特征较强；`FA-spec mat-ageing`这一行，在多数皮层中层区域偏紫，与PA模块的分布不同
  - 右侧：PA、FA相关模块的PC1空间地图
    - 右侧两张图与左下使用同一张切片、相同的spot坐标，只是改用模块的PC1分数着色
    - 右上`PA-spec whole`：PA相关模块
    - 右下`FA-spec mat-ageing`：FA相关的成熟至衰老模块
    - 紫色较低，绿色到黄色较高
  - PA相关模块主要分布于皮层灰质，FA相关模块富集于白质

![AD_4](/upload/md-image/other/AD_4.webp){:width="800px" height="800px"}

- 4a：小胶质细胞轨迹怎样建立，同3a
  - 小胶质细胞的转录状态可以组织成与发育阶段相关的连续结构
- 4b：小胶质细胞有哪些动态模块，同3e
  - 早期模块整体降低，成熟相关模块在中间状态较高，衰老模块在较晚状态升高
- 4c：小胶质细胞模块富集哪些疾病遗传信号，同3f
  - 发育模块与部分精神性状相关，较晚模块则出现神经系统及免疫相关性状的富集
- 4d：小胶质细胞从早期到晚期具体改变了什么，同3g
  - HDAC4、RUNX1和HIF1A等被列为较晚模块的候选调控因子
  - 早期模块涉及神经元黏附、学习及部分蛋白稳态功能；较晚模块涉及细胞迁移、炎症反应、未折叠蛋白反应、PERK相关应激过程
  - 小胶质细胞的较晚转录状态包含免疫活动与蛋白质稳态应激程序
- 4e：OPC到少突胶质细胞的路径怎样得到，同3a
  - 与已知OPC向少突胶质细胞成熟的生物学关系相符
- 4f：少突谱系为何只有两个主要模块，同3e
  - 发育模块在早期状态较高，随后下降；成熟–衰老模块随状态推进而建立
  - 表明该谱系最主要的变化轴，是从早期状态向成熟髓鞘相关程序的转换
- 4g：3d+3f
  - OPC状态具有较高的部分精神疾病及肥胖相关评分，成熟少突胶质细胞状态具有较高的AD相关评分
- 4h：两个少突模块的功能和候选TF是什么，同3g
  - 发育模块：神经系统发育、突触传递等。成熟–衰老模块：髓鞘形成、蛋白定位到细胞膜等
  - CTNNB1、PPARGC1A和ESR1等被识别为发育模块的候选调控因子
  - 早期较高的是发育相关程序，后期建立的是成熟少突细胞所需的髓鞘等功能程序
- 4i+4j：同3h
  - 部分发育模块主要分布在皮层，成熟或衰老模块在白质更高

![AD_5](/upload/md-image/other/AD_5.webp){:width="800px" height="800px"}

- 5a：9条兴奋性神经元轨迹怎样得到，同3a
- 5b：不同类别的成熟顺序怎样判断，同3c
  - Deep-non-IT较早成熟，Deep-IT其次，Upper-IT较晚：与皮层发育中深层先于浅层的总体规律相符
- 5c：2,686个动态基因怎样组织成8个模块，同3e
  
  | 模块名称                       | 含义                                             | 对应前面概括的哪类          |
  | ------------------------------ | ------------------------------------------------ | --------------------------- |
  | **dev**                        | 多条EN轨迹共有的发育期表达程序                   | 共有的发育程序              |
  | **Deep-layer-spec dev-mat**    | 深层神经元在发育至成熟阶段的表达程序             | 深层相关程序                |
  | **Upper-layer-spec whole**     | 浅层神经元贯穿整条拟时序的表达特征               | 浅层相关程序                |
  | **Deep-layer-spec mat**        | 深层神经元在成熟阶段的表达程序                   | 深层相关程序                |
  | **L5_6_NP-spec mat-aging**     | L5_6_NP亚类在成熟至衰老阶段的表达程序            | 特定亚类相关的成熟–衰老程序 |
  | **Deep-non-IT-spec mat-aging** | 深层非端脑内投射神经元在成熟至衰老阶段的表达程序 | 深层相关的成熟–衰老程序     |
  | **Upper-layer-spec mat-aging** | 浅层神经元在成熟至衰老阶段的表达程序             | 浅层相关的成熟–衰老程序     |
  | **mat-aging**                  | 多类EN共同具有的成熟至衰老阶段表达程序           | 跨类别共享的成熟–衰老程序   |
  
- 5d：这些模块是否保留皮层层次，同3h
- 5e：兴奋性神经元模块涉及什么功能，同3g
  - 发育模块富集：神经元生成、神经元发育、轴突导向
  - 成熟–衰老模块富集：突触传递、离子运输、部分细胞外基质相关过程
  - TF分析还提示不同模块包含共同及特异的候选调控网络，例如SREBF2相关的胆固醇代谢网络
- 5f：11条抑制性神经元轨迹如何分类，同3a
  - 对抑制性神经元独立重建轨迹，得到11条路径，再根据已知发育来源分为MGE来源和CGE来源
  - MGE来源：胚胎时期起源于MGE（内侧神经节隆起）的细胞，CGE是尾侧神经节隆起
- 5g：MGE和CGE的总体成熟过程是否不同，同3c
  - 两条总体曲线较相似，说明两类抑制性神经元的总体成熟时间模式相近
- 5h：抑制性神经元有哪些动态模块
  - 筛选到2,036个traDEGs，经过相同流程得到8个模块：CGE特异发育模块、共同发育模块、MGE特异发育模块、若干亚类特异成熟–衰老模块、共同成熟–衰老模块
- 5i：抑制性神经元的功能怎样改变，同3g
  - 发育模块：神经系统发育、轴突形成和导向
  - 成熟模块：突触传递、离子运输
  - 部分特异模块：细胞外基质、钙离子反应等
  - 不同发育来源的神经元既有特异程序，也共享连接建立及成熟后突触功能维持的需求

![AD_6](/upload/md-image/other/AD_6.webp){:width="800px" height="800px"}

- 首先对供体级表达回归年龄和其他协变量，取得残差，再根据供体死亡时间拟合24小时节律：$$y(t)=M+\beta_c\cos\left(\frac{2\pi t}{24}\right)+\beta_s\sin\left(\frac{2\pi t}{24}\right)+\varepsilon$$
  - $$M$$：节律的平均水平（曲线的平均高度），即MESOR
  - 振幅：波动幅度（从平均高度到峰值的距离，反映波动大小）
  - 相位：峰值出现时间
  - 24小时节律：某个指标以大约一天为周期，有规律地升高和降低。这里研究的指标是“某个基因在某类细胞中的表达量”。例如，一个基因上午逐渐升高、下午达到峰值、夜间降低，第二天再重复类似变化，就表现出日节律

  | 供体 | 死亡发生在一天中的时刻 | 基因X的校正后表达 |
  | ---- | ---------------------- | ----------------- |
  | A    | 凌晨2点                | 低                |
  | B    | 上午8点                | 中等              |
  | C    | 下午2点                | 高                |
  | D    | 晚上8点                | 中等              |

  - 这项研究中，每名供体都提供一份死后脑组织，作者用死亡发生的时刻，给这份表达数据标上日内时间标签
  - 把许多供体放到一起，便可以考察“下午去世的供体，基因X是否普遍表达较高；凌晨去世的供体，是否普遍较低？”
- 6a：为什么比较YA＋MA与LA
  - 作者收集死亡时间，并校正时区、夏令时、地点等因素，将其转换为相对于当地日出的Zeitgeber Time：ZT0对应日出，ZT12对应日出后12小时
  - 发育期已知死亡时间的样本较少；青年组单独分析时，一天中的时间覆盖存在较大缺口。因此合并青年和中年：
    - YA＋MA：20–59岁，119名供体
    - LA：≥60岁，77名供体
  - 圆周上每个点是一名供体。图的作用是检查两组是否覆盖全天，从而支持24小时节律拟合
- 6b：最严格标准下，哪些基因具有节律
  - 作者在每个年龄组、每个亚类中，对每个基因拟合cosinor模型，检验是否存在24小时节律，再进行BH校正（FDR<0.05）
  - 还通过打乱死亡时间的置换分析检查节律结果的稳健性
  - YA＋MA检出64个节律信号，分布于11个亚类，其中44个来自浅层IT兴奋性神经元；LA仅有IN_LAMP5_RELN中的VCAN通过该阈值
- 6c：较宽松标准下（P<0.01），两组有哪些节律差异
  - 将条目分成：仅YA＋MA有节律、仅LA有节律、两组都有节律
  - 横轴是细胞亚类，上下方向用于区分两年龄组，柱长表示节律条目数，黄色表示两组共有的部分，深红色或黑色部分标记两组R<sup>2</sup>显著不同的条目
  - 多数亚类在YA＋MA中有更多节律条目，但小胶质、少突等亚类在LA中也出现较多信号
- 6d：节律基因通常在什么时候达到峰值
  - 对检出的节律基因，作者根据cosinor拟合参数估计峰值时间，再按亚类和年龄组展示分布
  - 横轴是一天中的ZT，每个小图对应一个亚类，两种颜色对应两年龄组
  - 图中常出现清晨和较晚时段两个峰值集中区间，说明不同基因程序存在不同时间安排
- 6e：ARNTL的节律怎样随年龄改变
  - 以核心时钟基因ARNTL为例，分别展示不同亚类的cosinor拟合曲线，并按EN、IN、glia排列
  - 横轴是死亡时间ZT，纵轴是校正后的相对表达，实线是拟合节律，透明带是95%置信区间，同一面板中的多条曲线来自不同亚类
  - 比较两年龄组，可以观察波动幅度和峰值时间是否改变
- 6f：PER3是否给出相同证据
  - 方法与Fig.6e相同，基因换成PER3
  - YA＋MA中的部分神经元亚类呈现较清楚的周期波动，LA中波动减弱或时间关系改变
  - ARNTL和PER3位于时钟反馈网络的不同环节，因此二者本来就不要求在同一时刻达到峰值。需要观察的是两年龄组之间，原有节律强度和时间组织是否保留
- 6g：青年及中年核心时钟网络的时间组织怎样展示
  - 选取核心时钟网络基因，将它们按功能环节排列，展示每个亚类的节律显著性和峰值时间
  - 横轴是峰值时间，纵轴是时钟基因或功能分组，每个圆点对应某基因在某亚类中的结果，颜色区分细胞class，圆点大小对应 $$-\log_{10}P$$，表示节律证据强弱
  - 青年及中年组中，多个时钟环节表现出相对有组织的峰值安排
- 6h：晚年核心时钟网络发生什么变化
  - 与Fig.6g相同的基因、编码方式和分析方法，换成LA结果
  - 与g比较：一些基因的节律显著性降低，不同亚类的峰值时间更分散，原有时钟环节之间的时间关系减弱
  - 对两组均有节律的59个条目进一步检验，发现29个峰值时间显著不同，支持年龄变化不仅涉及强弱，也涉及时间安排
- 6i：节律变化涉及哪些功能
  - 将节律基因按年龄组、亚类及峰值时间分组，再进行enrichR富集
  - 峰值时间还被归为Sunrise组（ZT0–8和20–24）和Sunset组（ZT8–20），图中重点展示昼夜时钟相关功能和未折叠蛋白反应
  - YA＋MA的节律基因具有较明确的时钟通路富集，LA中部分小胶质和少突胶质细胞节律基因涉及未折叠蛋白反应，部分晚年应激程序具有不同的峰值时间偏好

| 分析                   | 实际输入                            | 主要统计单位              |
| ---------------------- | ----------------------------------- | ------------------------- |
| 细胞组成随年龄变化     | 每名供体各细胞亚类的细胞核数量      | 供体                      |
| 基因表达随真实年龄变化 | 按供体×细胞亚类汇总的pseudobulk表达 | 供体                      |
| 细胞状态拟时序         | 某个谱系内的单核表达及细胞连接图    | 细胞，随后汇总为metacells |

| 研究问题                               | 对应分析                       |
| -------------------------------------- | ------------------------------ |
| 不同细胞的相对数量如何随年龄变化？     | 细胞组成建模及RNAscope验证     |
| 哪些生命阶段的表达变化最多？           | 分年龄段的pseudobulk差异分析   |
| 基因表达在整个生命周期中怎样变化？     | 真实年龄的非线性回归和轨迹聚类 |
| 不同细胞亚类是否出现共同的衰老变化？   | mashr分析年龄效应的共享程度    |
| 各细胞谱系有哪些发育、成熟和衰老程序？ | UMAT、Monocle3拟时序和基因模块 |
| 这些程序对应哪些功能、疾病和解剖位置？ | GO、MAGMA、scDRS及空间转录组   |
| 老年细胞的昼夜节律是否改变？           | 根据死亡时间进行cosinor建模    |

| 分析      | 输入与原理                                         | 可以支持的结论                   |
| --------- | -------------------------------------------------- | -------------------------------- |
| GO富集    | 模块基因与功能条目重叠                             | 模块涉及哪些生物过程             |
| MAGMA     | GWAS信号汇总到基因，并考虑LD，检验基因集合富集     | 模块是否富集某性状的遗传关联     |
| scDRS     | 用GWAS相关基因加权细胞表达，并与匹配对照基因集比较 | 哪些细胞状态较多表达性状相关程序 |
| decoupleR | 根据已知TF–靶基因关系推断活性                      | 哪些TF可能参与模块调控           |
| STRING    | 检查模块及候选TF之间的蛋白关联网络                 | 哪些候选因子在网络中联系较多     |
| Visium    | 用模块基因的PC1概括每个spot的表达                  | 模块主要分布在哪些解剖区域       |

正常人DLPFC的转录组随年龄呈非线性变化，发育期主要改变神经元程序，成年中期变化较少，晚年则出现胶质细胞免疫、应激和昼夜节律程序的变化
- 提供正常生命周期参考：作者将大范围年龄覆盖与细胞类型分辨率结合，说明正常DLPFC中的变化主要发生在哪些阶段、哪些细胞中
- 将年龄相关变化落实到具体功能：早期主要涉及神经元发育与突触建立，晚年更多涉及胶质细胞免疫、蛋白应激及节律变化
- 连接时间状态与解剖位置：神经元模块对应皮层层次，星形胶质细胞等模块对应灰白质分布，为转录模块提供了解剖背景

局限：
- 年龄轨迹由不同供体重建，不能替代同一人的纵向变化
- `基因表达量~年龄的非线性函数＋协变量`对全部亚类统一采用对数年龄的二阶多项式，便于比较，但未必最适合描述每类细胞的局部年龄变化
- 文章通过RNAscope验证部分细胞组成变化，并利用独立表达数据和空间转录组验证结果；但候选TF的调控作用、所谓神经保护程序，以及节律变化的功能后果，仍缺少直接干预实验验证
- 主队列主要来自单一脑区

**疾病差异应与正常年龄效应一起解释**：例如某个胶质细胞免疫程序在AD中升高，需要进一步判断它是否已经在正常老年人中升高，以及AD是否增加了其变化幅度或改变了涉及的细胞亚群

---

**几张图的串联关系**：
- Fig.1：建立正常DLPFC图谱，分析各亚类的相对组成、年龄解释的表达变异(aDEGs)，发现变化基因的功能与疾病遗传关联（发育期变化广泛、主要涉及神经元；青年及中年检出的年龄关联较少；晚年重新出现较多胶质细胞变化）
- Fig.2：引入连续非线性年龄模型，具体看基因改变与年龄之间的关系
- Fig.3–5：“同一个谱系内部，细胞状态对应哪些功能程序？”——从“供体年龄—基因表达”，进入“细胞转录状态—动态模块”。补入早期发育数据，对不同谱系分别重建状态路径，再用模块解释哪些细胞程序在细胞的不同时间状态下表达、对应哪些候选TF、富集哪些疾病遗传信号、是否对应合理的皮层层次或灰白质位置
- Fig.6：“除了随年龄改变，基因在一天中的时间安排是否也改变？”。fig.3–5的功能和调控网络分析出现节律相关线索，因此作者进一步提出日内时间的问题
- 总的来说，Fig.2以人的真实年龄为时间轴，分析各类细胞中的基因表达变化；Fig.3–5则以细胞转录状态构建拟时序，进一步解析各细胞谱系在发育、成熟和衰老过程中的表达程序；fig6从较大的年龄尺度精确到较小的一天的尺度

| 关键方法         | 原文短摘录或模型                                                            | 在本文中的实际含义                                     | 位置          |
| ---------------- | --------------------------------------------------------------------------- | ------------------------------------------------------ | ------------- |
| 供体级pseudobulk | “aggregating the counts for each donor”                                     | 在同一亚类内按供体汇总计数，供体构成主要生物学重复。   | Methods第15页 |
| 分年龄段aDEGs    | `expression ~ age + covariates`                                             | 每个年龄段内部检验连续年龄效应，而非只比较年龄组均值。 | Methods第17页 |
| 多重检验范围     | “at the study-wide level … for each group”                                  | 每个年龄组内对全部亚类及其基因检验作全局校正。         | Methods第17页 |
| 连续年龄轨迹     | `poly(log2(age + 1), d.f. = 2) + covariates`                                | 用统一非线性模型描述整个生命周期。                     | Methods第17页 |
| Fig.2b代表曲线   | “calculated the mean of the coefficients”                                   | 对cluster内年龄系数求平均，再生成曲线。                | Methods第18页 |
| 轨迹验证指标     | “R² (squared Pearson correlation)”                                          | 是预测与观察表达的相关系数平方。                       | Methods第18页 |
| traDEG筛选       | “adjusted P < 0.05 and Moran’s I ≥ 0.05”                                    | 检测表达在细胞图上的有组织变化。                       | Methods第19页 |
| 候选TF推断       | “TF–target interaction weights … CollecTRI”                                 | 根据已知调控关系及表达推断TF活性，再结合网络筛选。     | Methods第20页 |
| 空间模块评分     | “The first principal component (PC1) … representing module expression”      | 用多基因综合分数表达模块空间分布。                     | Methods第20页 |
| 节律建模         | “residualized expression … fit to a cosinor model separately in each group” | 先校正年龄等因素，再分别重建两年龄组的24小时节律。     | Methods第20页 |

#### Alzheimer’s disease genetics converges on microglial and neuronal dysregulation

[原文链接](https://www.nature.com/articles/s41586-026-11206-y)

Uffelmann、Wightman等，*Nature*，2026年10月28日。下文用`SD`加数字指Supplementary Data里的工作表。[补充信息（PDF）](https://media.springernature.com/original/springer-static/esm/art%3A10.1038%2Fs41586-026-11206-y/MediaObjects/41586_2026_11206_MOESM1_ESM.pdf) · [作者的分析代码](https://github.com/euffelmann/paper-pgc_alzheimers)

**研究背景**：前两项大型AD全基因组关联研究（[Wightman 2021](https://www.nature.com/articles/s41588-021-00921-z)和[Bellenguez 2022](https://www.nature.com/articles/s41588-022-01024-z)）已经找到约80个风险位点，涉及免疫、脂质和淀粉样蛋白代谢，但常用的LD score regression(LDSC)估计，常见SNP捕捉到的AD遗传力只有约5%。因此作者想要探究在扩大样本、纳入更多祖源和家族史信息后
- 能否发现此前尚未鉴定的AD遗传风险位点？
- 这些遗传风险位点主要指向哪些候选效应基因和分子通路？
- AD遗传风险是否优先富集于某些细胞类型，尤其是小胶质细胞和神经元？
- 能否利用这些遗传信息进一步估算AD遗传力，并建立具有一定临床预测价值的多基因风险评分？

一些概念：
- SNP是同一个DNA位置上单个碱基的差异
- GWAS是全基因组关联研究，它逐个检验这些变异与患病是否有关。如果一段DNA里出现了显著关联信号，就可以把这段区域记作一个风险位点，一个风险位点可以包含多个SNP和多个基因
- SNP遗传力约5%：这群人有的更容易患AD、有的更不容易，而这种人与人之间的差异，约有5%可以归于研究所捕捉到的SNP遗传效应
- LD：连锁不平衡，指同一条染色体上两个邻近位点的某些等位基因往往一起遗传，或者说，两个位点的等位基因组合在群体中出现的频率，偏离了它们独立出现时的预期。比如A变异和B变异常被一起遗传，如果真正影响AD风险的是B，那么即使GWAS只检验A，也可能看到关联
- LD分数：在同一条染色体上，位点1是G时，位点2大多是T；位点1是A时，位点2大多是C。那么，即使只知道位点1是G，也能推测位点2更可能是T。这种对应关系越强，两个位点之间的R<sup>2</sup>就越接近1

  计算位点1的LD分数时，会把它和附近各个SNP的R<sup>2</sup>加起来。比如它和三个邻近SNP的R<sup>2</sup>分别是0.8、0.6、0.1，位点1的LD分数就是1.5
- LDSC：连锁不平衡评分回归。和周围变异联系更多的SNP，在GWAS里是不是平均显示出更强的AD关联？这些SNP更容易间接发现附近风险变异的信号。给每个SNP画一个点。横轴是它的LD分数，纵轴是它在GWAS中与疾病的关联强度，看关联强度随LD分数升高了多少（斜率），用它估算这些SNP合起来能解释多少SNP遗传力

**数据**：

| 数据                   | 来源与规模                                                                                                                                                                                                                                                | 用在哪一步、哪张图                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 主研究队列（PGC-ALZ3） | 30个队列，具体来说是各队列的GWAS汇总统计，即每个SNP的效应值、标准误、P值和样本量等<br>约281.5万人（109,479名AD病例、2,131,799名对照、74,141名proxy病例、499,708名proxy对照）<br>覆盖欧洲、非洲、东亚、美洲混合和南亚祖源，其中欧洲祖源约占有效样本量的91% | AD风险位点发现（Fig.1–2）<br>为细胞富集、遗传力估计和PGS训练提供GWAS数据（Fig.3–4） |
| 旧位点复核子集         | 从本研究的30个队列中，挑出与Wightman 2021和Bellenguez 2022两项旧GWAS均无重叠的样本                                                                                                                                                                        | 复核既往风险位点（Supplementary Fig.4、`SD6–7`）及通路结果（`SD13`）                |
| PGS测试队列            | 临床队列为DemGene和Gothenburg<br>生物样本库为TwinGene、UK Biobank和BioBank Japan                                                                                                                                                                          | 评估PGS在留出队列中的表现（Fig.4b、Extended Data Fig.6–7）STSA用于补充比较          |
| 非AD脑表达参考         | Siletti海马、Allen中颞回、GSE168408成人前额叶、PsychENCODE成人脑                                                                                                                                                                                          | 细胞类型表达富集（Supplementary Fig.7a）                                            |
| AD单核差异表达         | [Nakatsuka等的前额叶单核RNA测序汇总结果](https://doi.org/10.1038/s41467-025-62579-z)                                                                                                                                                                      | AD病例与对照的细胞类型差异表达富集（Fig.3）                                         |
| 小胶质细胞状态         | [Sun等定义的12种状态基因集](https://doi.org/10.1016/j.cell.2023.08.037)                                                                                                                                                                                   | 小胶质细胞状态富集（Supplementary Fig.7b）                                          |
| 分子QTL                | 已发表的脑组织和细胞类型表达、剪接及蛋白丰度QTL                                                                                                                                                                                                           | 风险位点的效应基因搜索（Table 1、`SD9`）                                            |
| 遗传分析参考数据       | UK Biobank、1000 Genomes及BaselineLD                                                                                                                                                                                                                      | LD参考和遗传力、PGS分析（Fig.4）<br>UK Biobank基因型另用于遗传力模拟（`SD18`）      |

- 主研究队列：

  | 遗传祖源          |        病例 |          对照 |  Proxy病例 |   Proxy对照 | N<sub>eff</sub>约值 |
  | ----------------- | ----------: | ------------: | ---------: | ----------: | ------------------: |
  | EUR，欧洲         |     100,806 |     2,026,274 |     59,136 |     383,282 |             379,465 |
  | AFR，非洲         |       4,379 |        66,731 |      7,583 |      53,432 |              21,163 |
  | EAS，东亚         |       3,962 |         4,074 |      6,445 |      53,918 |              13,790 |
  | AMR，美洲混合祖源 |         217 |        34,260 |        460 |       1,626 |               1,222 |
  | SAS，南亚         |         115 |           460 |        517 |       7,450 |                 852 |
  | **合计**          | **109,479** | **2,131,799** | **74,141** | **499,708** |         **416,493** |

  - EUR的病例–对照数据包括IGAP、FinnGen、deCODE、UK Biobank等，UK Biobank同时贡献本人诊断和父母史数据
  - AFR主要来自Million Veteran Program，另有All of Us和UK Biobank
  - EAS的直接病例–对照汇总统计来自[Shigemizu等的研究](https://doi.org/10.1038/s41398-021-01272-3)，proxy来自日本东北医学超级生物样本库（TMM），BioBank Japan在本文用于东亚人群的PGS预测评估
  - AMR来自All of Us
  - SAS来自UK Biobank
- Proxy：用父母的患病史作为“代理表型”（DNA是本人的，但根据他报告的父母病史来分组）
  - Proxy病例：报告父母中至少一人患AD或痴呆
  - Proxy对照：报告父母没有AD或痴呆病史
- N<sub>eff</sub>：有效样本量。以病例和对照各占一半的研究为参照，大约需要多少人才能达到同样的统计功效（检出真实SNP–AD关联的能力），是根据实际病例数和对照数计算出来的折算值
  - 对每个队列，先用该队列的实际病例数和对照数计算：$$N_{\mathrm{eff}}=\frac{4}{1/N_{\mathrm{case}}+1/N_{\mathrm{control}}}$$
    - 对于用父母病史分组的proxy数据，作者把公式算出的有效样本量再除以4
    - 做荟萃分析时，再把各队列对该SNP贡献的有效样本量加起来
  - 用于
    - 比较各组能提供多少统计信息：Extended Data Fig.1用它展示不同祖源对主GWAS的贡献，比如欧洲祖源约占有效样本量的91%
    - 筛选样本信息充足的SNP：论文只保留有效样本量达到该分析中最大值的60%的SNP，如果某个SNP只在少数队列中有结果，合计有效样本量低于这个门槛，就会被滤掉
    - 作为下游分析的样本量输入：例如做局部遗传相关分析时，作者把N<sub>eff</sub>输入LAVA，并以N<sub>eff</sub>/2分别填写等效病例数和对照数

![AD_2_1](/upload/md-image/other/AD_2_1.webp){:width="600px"}
- 上方是样本数据构成
- 中间左侧：曼哈顿图，表示全基因组关联分析
  - 把五个祖源的GWAS结果做固定效应荟萃分析（把不同队列对同一个SNP的效应估计做加权平均），得到每个SNP的合并p值。用这张结果表中的染色体、基因组坐标和p值画图
  - 每个点代表一个SNP；横轴把第1–22号染色体从左到右接起来，点按基因组坐标排列，蓝色和灰色交替区分相邻染色体；纵轴是$$-\log_{10}(P)$$，所以p值越小，点越高；横虚线对应全基因组显著阈值$$P=5\times10^{-8}$$，换成纵轴的数值约为7.3
  - “127 Loci”：风险区间的汇总数，包括五祖源合并分析发现的118个区间，以及只在欧洲祖源分析中达到显著阈值的另外9个区间
- 中间右侧：作者公开发布的GWAS结果目录，表示同一项研究提供了哪些版本的GWAS汇总统计
  - All和五个祖源缩写：All是五个祖源合并分析的结果，EUR、AFR、EAS、AMR、SAS分别是欧洲、非洲、东亚、美洲混合和南亚祖源单独分析的结果
  - Proxy和CC：Proxy用受试者报告的父母患病情况定义代理表型；CC是病例–对照分析，按受试者本人的AD状态分组
  - 下方三支：♂和♀表示男性、女性分层分析；Excluding UKB表示剔除UK Biobank后重新做荟萃分析得到的结果，可用于在UK Biobank中独立验证风险评分
- 下方有三条分析路线：
  - 左侧从SNP到基因，再到通路与细胞：把GWAS算出的基因关联结果和数据库已有的功能基因名单比对，得到免疫激活、脂质结合、淀粉样蛋白分解代谢和细胞黏附等相关功能；再与脑表达数据相接，定位到小胶质细胞及部分神经元表达程序
  - 中间估计遗传力与预测能力：全基因组的SNP加起来，对AD易感性有多大贡献？把这些信息用到另一批人身上，能帮我们区分AD病例和对照吗？
    - 左边两柱用左侧纵轴读LDSC和SBayesRC估计的责任度遗传力，右边预测柱用右侧纵轴读加入多基因评分(PGS)后增加的解释度
  - 右侧解释候选基因：一部分通过药物–基因数据库查已有靶点证据，一部分通过其他疾病或病理表型的GWAS查共享区域
    - 上方的48是127个风险位点中与既往研究对照后 新发现的数量，下方的药丸和病理小图是候选基因的后续注释

![AD_2_2](/upload/md-image/other/AD_2_2.webp){:width="600px"}

**Fig.2 多祖源GWAS怎样找出风险位点**
- **从各队列的病例和对照得到一个SNP的关联结果**
  - 在各队列内分祖源做logistic回归。用SNP的效应等位基因剂量解释AD病例状态，主要模型包括性别、年龄、年龄平方、年龄与性别的交互、前20个基因型主成分(PC)及各队列的协变量。PC用来控制遗传群体结构。Proxy GWAS的结局换成受试者报告的父母患病状态
  - 每个SNP得到效应估计$$\hat\beta$$、标准误$$SE$$和双侧P值。$$\beta$$表示多一份效应等位基因时患病log odds的变化，$$\mathrm{OR}=e^\beta$$。OR大于1表示该等位基因与较高的患病优势相关
  - 合并前统一到GRCh37，核对效应等位基因及其频率，过滤低频、低填补质量或无法对齐的变异。比如一个队列以T计算效应，另一个队列以C计算同一SNP的效应，合并前要把两份效应换到同一个等位基因上
- **用METAL合并同一个SNP在多个队列里的结果**
  - 先在祖源×表型（病例–对照、proxy）内合并，再在同一表型下跨祖源合并，最后合并病例–对照和proxy。得到各版本的汇总统计后，各自保留N<sub>eff</sub>至少达到该版本最大值60%的SNP。五祖源主分析最终有8,152,095个SNP
  - 固定效应荟萃分析假定同一个SNP在参与合并的各组有共同效应，用逆方差加权 $$\hat\beta_{\mathrm{meta}}=\frac{\sum_i w_i\hat\beta_i}{\sum_i w_i},\quad w_i=\frac{1}{SE_i^2}$$
    - $$i$$是参与合并的队列或分层结果。比如A和B报告的效应分别为0.10和0.15，如果A的标准误是B的一半，A的权重是B的4倍，合并效应是0.11
    - 合并标准误为$$SE_{\mathrm{meta}}=1/\sqrt{\sum_i w_i}$$。用合并效应除以合并标准误，得到计算双侧P值的Z统计量。Fig.1中间和Fig.2的每个点都来自这一步的SNP结果
- **Fig.2的圆形曼哈顿图怎么画**
  - 作者用R包CMplot把1–22号染色体按顺时针排列，点沿圆周的位置由SNP的基因组坐标决定，离内圈越远，$$-\log_{10}(P)$$越大。蓝色和橙色区分相邻染色体
  - 只画$$P<5\times10^{-5}$$的SNP，深色点达到全基因组显著阈值$$P<5\times10^{-8}$$，浅色点只达到绘图阈值。径向刻度上限设为75，APOE和BIN1旁的箭头表示其最强SNP超出了绘图范围，图注给出的$$-\log_{10}(P)$$分别约为5,697和108
  - 外圈标的是作者为风险区间提名的候选效应基因，红字对应新位点。点的位置和颜色来自五祖源合并GWAS，候选基因标签也包括后来并入总表的EUR特有显著位点。例子是第17号染色体的MNT–SGSM2–DPH1–RAP1GAP2区间，EUR里达到显著阈值，合并后仍有提示性信号
  - 峰的高度表示关联证据，效应大小要读OR和置信区间。例如Table 1中SYK区间的rs34221447，T的频率约21.6%，每增加一份T的OR约0.96（95% CI 0.95–0.98，$$P=2.41\times10^{-9}$$）
- **Extended Data Fig.2和SD2 怎样从五祖源合并的118个和EUR的114个得到127个**
  - 在每套GWAS里，先找出$$P<5\times10^{-8}$$的SNP。以每个显著SNP为中心向两侧各扩250 kb，把同一染色体上重叠的窗口归成一个区间。区间里P值最小的SNP记为lead SNP，用于代表这个关联峰
  - Extended Data Fig.2把EUR、AFR、EAS、AMR、SAS的结果各画一张线性曼哈顿图。每个面板横轴是染色体位置，虚线是同一显著阈值，纵轴范围随面板变化。EUR画到125，APOE峰超出范围。EUR有114个位点，AFR有TREM2、SORL1和APOE三个，EAS有SORL1和APOE两个，AMR和SAS在当前样本下没有过线。各组的检出能力与样本量、等位基因频率和LD结构有关
  - 用`SD2`的`Ancestries`列按风险区间数一遍。两个分析里同时显著的区间计一次

  | 区间在哪个分析中显著  |  区间数 | 其中新位点 |
  | --------------------- | ------: | ---------: |
  | 五祖源合并和EUR均显著 |     105 |         31 |
  | 仅五祖源合并显著      |      13 |         10 |
  | 仅EUR显著             |       9 |          7 |
  | **合计**              | **127** |     **48** |

  - 五祖源合并的118个是105＋13，EUR的114个是105＋9。EUR额外的9个在合并结果中仍有$$P<10^{-5}$$的提示性信号。新旧位点由作者与既往GWAS位点对照后标注，见`SD2–4`

**Extended Data Fig.4和Supplementary Fig.10 加入proxy后增加了什么**

- **先把proxy的效应换到与直接病例–对照GWAS相近的尺度**
  - 作者分别做母亲病史和父亲病史的GWAS，再合并汇总统计。双亲均患病的受试者随机分入其中一边。受试者基因型只反映患病父母传到子代的部分遗传信息，用本人基因型去关联父母的疾病，估计的效应会被稀释
  - 所以作者把proxy结果的$$\hat\beta$$和$$SE$$都乘2。同一个SNP的$$\hat\beta/SE$$及P值保持一致，合并时这份结果的逆方差权重变成校正前的1/4。这也与前面计算proxy有效样本量时除以4对应
- **Extended Data Fig.4 看两种表型各自检出哪些区间**
  - 镜像曼哈顿图（Miami plot），上半部是病例–对照分析（N<sub>eff</sub>＝353,189），下半部是proxy分析（N<sub>eff</sub>＝60,826）。两边每个点的高度都来自$$-\log_{10}(P)$$，向下是镜像布局。虚线对应$$P=5\times10^{-8}$$，画到100时截去APOE峰
  - 病例–对照有95个显著区间，proxy有12个，其中10个在病例–对照也显著，另外两个在病例–对照中有提示性信号。加入proxy后，论文报告最终127个区间，比仅用病例–对照时多32个，新增达阈值的区间有24个是既往未报告的新位点
- **Supplementary Fig.10a、b 看两种表型估出的效应是否一致**
  - 10a把两边都测到的124个lead SNP用同一效应等位基因对齐。横轴是病例–对照的log OR，纵轴是校正后的proxy log OR，横竖误差线是95% CI。蓝线的斜率约1.069，$$R^2=0.96$$
  - 10b去掉效应最大的APOE区间lead SNP再画一遍。斜率约1.049，$$R^2=0.8927$$。这个结果说明，一致性在去掉最大效应点后仍较高，支持把proxy用于扩大位点发现的样本信息。家族史数据的参与选择仍可能影响与教育程度等其他性状的遗传相关分析（Supplementary Note 1）

其余GWAS补图

| 图                        | 怎样得到和怎样读                                                                                                                                                                      | 主要结果                                                                                                                                          |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Extended Data Fig.3       | 仅用病例–对照数据，女性在上、男性在下，各自做GWAS后画镜像曼哈顿图。两个方向共用显著阈值，图的上限为30                                                                                 | 女性检出12个，男性6个，共有CR1、BIN1、MS4A2、PICALM、APOE。直接比较rs429358的ε4效应，女性OR为2.85，男性为2.52。各组的位点数还受各自有效样本量影响 |
| Extended Data Fig.5       | 每个祖源面板放病例–对照、proxy和合并三组rs429358效应及95% CI。横轴是按T等位基因编码的log OR，负值对应C等位基因（标记ε4）风险较高                                                      | ε4效应在AFR约为OR 1.7，在EAS可到约3.4。AMR来源队列缺少rs429358。Supplementary Fig.5也显示EUR各队列的效应差异较大                                  |
| Supplementary Fig.1左、右 | 横轴为METAL固定效应的$$-\log_{10}(P)$$，纵轴为在祖源内固定效应合并、跨祖源用METASOFT RE2随机效应模型得到的结果。左图比较126个非APOE lead SNP，右图放大其中$$-\log_{10}(P)<35$$的120个 | 各点基本贴着对角线，允许各祖源效应不同后，所检验位点的显著性整体接近                                                                              |
| Supplementary Figs.2–3    | Fig.2列48个新位点，Fig.3列79个已知位点。每行一个区间，每列一个分层GWAS，用该区间内最小的P值着色，红色为$$P<5\times10^{-8}$$，橙色为$$P<10^{-5}$$                                      | 新位点经常在合并样本中越过阈值。比较同一lead SNP在不同组里的效应时查`SD5`                                                                         |
| Supplementary Fig.4       | 用与旧GWAS无样本重叠的队列重新做GWAS，按同一个等位基因比较Bellenguez 2022可在两边找到的60个lead SNP的log OR                                                                           | 效应方向一致，相关系数$$r=0.98$$。区间层面的验证结果见`SD6`，lead SNP复核见`SD7`                                                                  |
| Supplementary Fig.5       | EUR队列的rs429358森林图。每行是一个队列或分层结果，方块代表效应估计，横线是95% CI，底部菱形是合并结果                                                                                 | 合并的T等位基因效应约为−1.02，跨队列异质性$$I^2$$接近98%。读Extended Data Fig.5时要考虑队列层面的表型、取样等差别                                 |

**Table 1和Fig.1右侧 从风险区间到候选效应基因**

- **效应基因（effector gene）是作者推测可能介导遗传风险的基因**
  - 先用PolyFUN的SuSiE实现做精细定位。输入关联区间里各SNP的GWAS结果和参考LD。由于难以获得与荟萃分析样本完全匹配的LD矩阵，本文每区间最多拟合一个因果变异。输出的PIP表示某SNP在模型中为因果候选的后验概率，可信集合将有较大后验支持的SNP列出来
  - FLAMES用可信集合里变异到基因的功能注释和MAGMA、PoPS等得分给候选基因排序。MAGMA看该基因附近是否汇聚GWAS关联，PoPS看它的功能特征是否和全基因组其他有强关联的基因相似。作者用五祖源和EUR的汇总结果，分别配1000 Genomes和UK Biobank参考LD
  - 候选基因优先考虑既往外显子组关联研究（ExWAS）的罕见变异证据，然后看FLAMES。已知位点也查既往GWAS的基因提名。新位点结合QTL共定位、MR和实验文献，只有距离线索时保留最近基因。证据分散到多个基因时并列列出。Table 1是48个新位点，全部127个见`SD2`
- **共定位和孟德尔随机化（MR）分别问什么**
  - QTL是与某个可量化分子性状相关的遗传变异。eQTL关联基因表达，sQTL关联剪接，pQTL关联蛋白丰度。做共定位时，作者先在1000 Genomes EUR参考里以与lead SNP的$$r^2>0.1$$界定分析范围，再把同一区域每个SNP的AD关联与QTL关联一起输入`coloc`。$$PP.H4$$是两套关联共享一个因果变异的后验概率。$$H3$$对应两套关联分别由不同变异驱动
  - MR取最强QTL作遗传工具。可以用$$\hat\beta_{G\to\mathrm{AD}}/\hat\beta_{G\to X}$$理解方向，其中$$G$$是工具SNP，$$X$$是分子性状，上下两个效应要对齐同一个等位基因。比值为正说明遗传预测的分子性状较高时AD的log odds也较高。作者要求$$PP.H4\ge0.8$$、MR的FDR<0.05、基因转录起始点距lead SNP不超过500 kb。对中介机制的解释还依赖遗传工具假设及实验验证
- **以第61号SYK位点为例**
  - Table 1中rs34221447是第9号染色体上的lead SNP。SYK是最近基因，同时获得FLAMES和共定位/MR的支持。`SD9A`中，小胶质细胞整体的SYK eQTL与五祖源AD信号的$$PP.H4=0.985$$，MR系数为−0.161，FDR为$$1.28\times10^{-4}$$，提示遗传预测的SYK表达较低与较高AD风险相关
  - SYK编码受体下游的酪氨酸激酶，参与TREM2介导的小胶质细胞对Aβ（β淀粉样蛋白）的反应。已有AD小鼠研究在敲除小胶质细胞SYK后观察到更多Aβ沉积。药物抑制SYK的研究考察过神经炎症等不同终点，解读时要看细胞背景、干预方式和终点（Supplementary Notes 4、6、12）

| 位点或基因             | 哪些证据支持它，可能涉及什么功能                                                                                           |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| DOK3，位点32           | 最近基因是FAM193B，QTL共定位和MR支持DOK3。小胶质eQTL的MR方向为正，DOK3与TREM2、INPP5D相关的免疫信号相接                    |
| KIF21B与CACNA1S，位点6 | 星形胶质细胞KIF21B eQTL与AD共定位，`SD9A`的$$PP.H4=0.91$$，MR指向较高表达与较高风险相关。CACNA1S是最近基因，编码钙通道亚基 |
| SNX2、GGA2             | SNX2参与内体蛋白分选。GGA2参与高尔基体和内体间的运输，与APP（淀粉样前体蛋白）及其切割酶BACE1的分选有关                     |
| AXL、KEAP1、RRM2B      | AXL属于TAM受体酪氨酸激酶，涉及小胶质细胞识别和清除Aβ。KEAP1调节NRF2抗氧化反应。RRM2B涉及脱氧核苷酸合成和DNA维护            |
| QPCT，已知位点8        | 之前提名PRKD3、NDUFAF7，本研究优先提名QPCT。它能催化Aβ第3位形成焦谷氨酸修饰，这种修饰的Aβ是donanemab识别的靶标             |

- **Fig.1右下的药物靶点和多效性**
  - 药丸图是把提名基因拿到DGIdb查药物–基因相互作用后汇总的结果，依据数据库证据评分和药物批准状态筛选。48个新位点中有17个基因与已批准用于其他适应证的药物存在相互作用，其中RRM2B、SYK、KEAP1、CACNA1S、AXL曾在AD相关研究里被探索。图里也放了已知位点新提名的QPCT。具体药物、研究模型和结果见`SD11`及Supplementary Note 6
  - 多效性是同一个遗传信号关联多个性状的可能性。作者把AD位点与其他疾病或病理表型的GWAS区间对照，再用局部遗传相关和共定位看信号是否可能共享。HDAC9区域已有神经原纤维缠结（NFT）及脑淀粉样血管病（CAA）的证据。C16orf95区域有脑脊液（CSF）中的磷酸化tau（pTau）信号，但该处AD和pTau的局部遗传相关未达显著
  - UBE2V1–SPATA2区间与ALS（肌萎缩侧索硬化）的共享证据较强，$$PP.H4=0.95$$，最可能的共享变异是rs113558364。该区间也见于FTD（额颞叶痴呆）的研究。UBE2V1涉及泛素化，SPATA2参与细胞死亡信号。GBA1是AD与帕金森病的另一个共享例子，TMEM163区域的两种疾病信号则分别指向不同变异（`SD12`、Supplementary Note 9）

**Fig.1左下 用MAGMA把SNP关联接到通路上**

- 先用MAGMA的SNP-wise mean模型把每个基因范围内的SNP关联汇成一个基因层P值。比如同一基因附近的多个SNP都带有信号，需要用LD参考处理这些点之间的相关性。主分析中UK Biobank参考的祖源比例与五祖源GWAS匹配，也用1000 Genomes参考做了复核
- 再问某个集合的基因是不是整体有更强的AD遗传关联。作者从MSigDB的C2、C5、C7和突触功能库SynGO取集合，保留至少10个基因的集合，共检验18,782个，按Benjamini–Hochberg校正后有72个达到FDR<0.05。FDR是假发现率，衡量被判为显著的结果中假阳性所占的预期比例
- 两个功能集合可能含有相同基因，也可能由有LD关联的基因共同贡献信号。作者做两两条件分析，把集合A和集合B同时放进MAGMA回归，看A的显著性比单独检验时下降多少
  - 例如A的P值原为$$10^{-6}$$，加上B后变为$$10^{-3}$$，A的$$-\log_{10}(P)$$由6降到3，按论文定义衰减比例为$$(6-3)/6=50\%$$。作者用超过30%的关系连边，按边介数（edge betweenness）给网络分群。最后得到13个含多个基因集的簇，以及21个单独的集合

| Fig.1标出的过程    | `SD13`的代表集合和基因                                 | 怎样联系到AD                                                                               |
| ------------------ | ------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| 免疫激活           | B细胞激活，FDR约0.0055，集合中有PLCG2                  | PLCG2传递免疫受体信号，也参与小胶质细胞反应                                                |
| 淀粉样蛋白分解代谢 | APP分解代谢，FDR约0.0072，涉及SORL1、APH1B和PSEN家族等 | 从SORL1的APP内体分选到含APH1B的γ分泌酶复合体，分别联系底物运输和蛋白切割                   |
| 脂质结合           | 磷脂酰胆碱结合，FDR约0.042                             | 这类集合涉及磷脂结合和膜相关过程。APOE介导脂质运输，是该研究中连接AD与脂质生物学的强效信号 |
| 细胞黏附           | 同型细胞间黏附调节，FDR约0.034                         | 同型指同类细胞之间的黏附，联系到细胞接触、膜蛋白与骨架组织                                 |

- 用与前两篇GWAS无样本重叠的队列重做，B细胞激活和APP分解代谢等集合仍有支持。`SD13`的A表给集合检验和分簇，B表可查部分集合中的基因层信号。FDR是集合层面的结果，具体基因可以用来理解功能线索。[B细胞激活基因集](https://www.gsea-msigdb.org/gsea/msigdb/human/geneset/GOBP_B_CELL_ACTIVATION.html) · [APP分解代谢基因集](https://www.gsea-msigdb.org/gsea/msigdb/human/geneset/GOBP_AMYLOID_PRECURSOR_PROTEIN_CATABOLIC_PROCESS.html)
- 未归进多集合簇的21个结果中，作者重点提到EphrinB反向信号（NCK2、RAC1）、谷胱甘肽代谢（GPX4、GSS）、Ras小GTP酶信号的正调控（RASGRP1、SHOC2）、细胞衰老中的鞘脂代谢（SPTLC1、DEGS1）和突触后内吞区（PICALM、HIP1R、DNM2）。比如GPX4利用谷胱甘肽还原脂质过氧化物，鞘脂合成与代谢则涉及细胞膜组成和生存信号。上述富集为通路提供遗传线索，通路活性及改变方向要结合表达或功能数据判断
- **Supplementary Fig.6** 把新位点提名的基因放到STRING网络里。节点是基因，各色连线是实验、共表达、数据库、文献挖掘等不同来源的联系。SYK、DOK3和AXL一带连接免疫和小胶质细胞反应，HIP1R、DNM2和SNX2的联系指向内吞和分选，DDX49、DDX55等所在组联系到rRNA加工。网络功能富集见`SD22`，与既知AD蛋白的进一步联系见Supplementary Note 7

**Supplementary Fig.7 非AD脑里哪些细胞平时较高表达AD关联基因**

- **7a 先看细胞类型**
  - 用四套非AD脑表达参考和前面的MAGMA基因层AD结果。以一套参考中的小胶质细胞为例，给每个基因放入两项表达信息，一项是小胶质细胞里的平均表达，另一项是该参考中所有细胞类型的平均表达。FUMA里的MAGMA回归检验，在控制第二项后，小胶质里表达较高的基因是否整体有更强的AD遗传关联
  - 第一步按337个“细胞类型×数据集”组合做Bonferroni校正，后续在数据集内和数据集间做条件分析，检查多个富集结果是否提供额外信息。图中纵向列出显著的细胞类型和对应的脑表达参考，颜色代表脑区，横轴是$$-\log_{10}(P)$$。图里显著项都指向小胶质细胞，最强的一项是Siletti海马CA1–2参考（$$P=5.87\times10^{-14}$$，`SD14`）。去掉19号染色体或proxy后仍有富集
  - 每套来源挑一个结果，取小胶质相对全体细胞平均表达升高最多的前10%基因。将四套名单取交集，再筛基因层AD关联$$P<0.05/18{,}439$$，得到30个基因，包括TREM2、SPI1、PICALM以及新位点中的PLCB2、DOK3和AXL（Supplementary Note 12）
- **7b 再看小胶质状态**
  - 将Sun等定义的12个小胶质状态标志基因集分别输入MAGMA，每次用“是否属于该状态的标志基因集”作为解释变量。横条越长，富集P值越小。虚线对应$$P<0.05/12\approx0.00417$$
  - 主分析中排在前面的是炎症II型（MG8，$$P=0.00682$$）、稳态（MG0）、炎症III型（MG10）和应激等状态，12个状态均未通过校正。换用1000 Genomes参考LD时MG8达到$$P=6.72\times10^{-5}$$，提示状态结果对LD参考有一定敏感性。稳妥的结论是小胶质细胞整体的富集有多套表达数据支持，具体炎症状态仍需进一步区分（`SD15`、Supplementary Note 11）

**Fig.3 AD病例中，哪些细胞的表达变化富集遗传信号**

![AD_2_3](/upload/md-image/other/AD_2_3.webp){:width="500px"}

- **先得到每个基因在各类细胞中上调、下调的证据**
  - Nakatsuka等收集17套AD前额叶单核RNA测序数据，用共同的运动皮层细胞参考统一注释。按“供体×细胞类型”汇总为pseudobulk，在各数据集内比较病例与对照。SumRank对各数据集中的上调和下调分别按证据强弱排序，将跨研究的排名汇总，并用置换估计P值。这样会优先选出在多套数据里表现较一致的基因
  - Uffelmann等取该研究补充数据第3表中的方向性P值。对每种细胞都生成两列，一个是该基因上调的$$-\log_{10}(P_{\mathrm{DE}})$$，另一个是下调的。原置换结果中记录为0的P值以$$10^{-10}$$代替
- **将差异表达和GWAS接起来**
  - MAGMA用多祖源GWAS算出的基因层关联统计作为因变量，分别以该细胞上调、下调的$$-\log_{10}(P_{\mathrm{DE}})$$做连续解释变量。比如小胶质的上调检验问，病例中上调证据更强的基因是否也有更强的AD遗传关联。主分析用了13,350个基因，每种细胞做两次单侧检验，检验的都是正相关
  - 横轴有21类细胞或亚类。蓝色是胶质细胞，绿色是内皮，浅紫是神经元。每类只画富集P值更小的方向，向上是病例中上调的程序，向下是下调的程序，柱长是$$-\log_{10}(P_{\mathrm{MAGMA}})$$。上下两条虚线对应42次检验的Bonferroni阈值$$0.05/(21\times2)\approx0.00119$$
  - OPC是少突胶质前体细胞。Sncg和Sst分别以SNCG（γ-突触核蛋白）和SST（生长抑素）命名，都是GABA能抑制性神经元亚类。L6 IT Car3是第6层端脑内投射（IT）、以CAR3为标记的谷氨酸能兴奋性亚类

| 过线的细胞及方向           |        Fig.3的富集P值 | 控制跨细胞平均差异表达后的P值 |
| -------------------------- | --------------------: | ----------------------------: |
| 小胶质细胞上调             | $$1.11\times10^{-4}$$ |         $$1.58\times10^{-6}$$ |
| Sncg抑制性神经元下调       | $$1.76\times10^{-4}$$ |                       0.00877 |
| Sst抑制性神经元下调        | $$2.06\times10^{-4}$$ |                        0.0104 |
| L6 IT Car3兴奋性神经元下调 | $$1.15\times10^{-3}$$ |                        0.0458 |

- **条件分析控制了什么**
  - 以上调分析为例，给每个基因加上它在所有细胞类型中平均的上调证据，再问这个基因在小胶质细胞中的上调是否还能解释额外的AD遗传关联。下调同理。小胶质上调仍过校正阈值，三个神经元下调信号保留名义显著（$$P<0.05$$），它们可能反映几个神经元亚类共有的下调程序。去掉19号染色体或proxy的结果方向一致，部分P值只达到名义显著（`SD16`）
- **可以落实到哪些基因**
  - 小胶质中取病例名义上调（$$P_{\mathrm{DE}}<0.05$$）且基因层遗传关联过线（$$P_{\mathrm{GWAS}}<0.05/18{,}439$$）的交集，得到31个。12个也在非AD参考的小胶质中高表达，包括SPI1、TREM2、BIN1、SORL1、AXL和APOE。MALT1是另一个例子，基因内最强SNP的$$P=7.27\times10^{-8}$$，汇总到基因层后显著，小胶质中也有上调证据。它参与髓系免疫细胞激活
  - 神经元要求Sncg、Sst、L6 IT Car3三类中均有名义下调，并且基因层AD关联过线，最后得到APH1B、SPRED2和ZKSCAN1。APH1B是γ分泌酶复合体的一部分，可联系到APP切割。SPRED2调节ERK信号，斑马鱼脑损伤研究将其降低与损伤后修复联系起来。ZKSCAN1是转录调节基因，其在AD中的具体作用仍待验证（Supplementary Note 12、`SD16`）

**从候选基因想到细胞里的机制**

| 要串起来的证据                                                 | 本文得到的结果                                                                                                                          | 可以提出的功能解释                                                                                                                                     |
| -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 小胶质SYK，位点61 → 细胞eQTL共定位和MR → 已有功能实验          | rs34221447所在区间有AD关联。小胶质细胞SYK eQTL与AD共定位，MR方向指向较低表达与较高风险。已有小鼠研究也将小胶质SYK与Aβ沉积及吞噬反应相连 | SYK参与TREM2应答，提示Aβ周围的免疫信号和吞噬可能介入遗传风险。INPP5D、BLNK、HAVCR2、PICALM、AXL、FCER1G、PLCG2从调节受体信号、内吞或吞噬等环节提供线索 |
| 神经元APH1B，位点88 → 基因层GWAS关联＋三个亚类的下调 → APP加工 | `SD2`记录的lead SNP为rs117618017。`SD16`中APH1B的基因层$$P=2.25\times10^{-7}$$，Sncg、Sst、L6 IT Car3中均名义下调                       | APH1B是γ分泌酶亚基，可能把神经元表达变化接到APP加工。上下游关系及方向还需要细胞功能实验                                                                |
| 星形胶质细胞KIF21B                                             | 位点6的星形胶质细胞eQTL共定位和MR指向高表达与高风险相关                                                                                 | 结合既往文献，作者提出异常星形胶质细胞活化可能影响Aβ病理                                                                                               |
| 少突胶质细胞MAF                                                | 位点99在多个少突胶质eQTL数据中共定位及MR显著，方向指向低表达与高风险相关                                                                | MAF参与转录调节，可能联系到髓鞘生成和维持                                                                                                              |

- SYK这条证据链从位点和分子QTL出发，APH1B这条从病例–对照差异表达和基因层遗传关联的交集出发。做汇报示意图时，可以沿表中两条链分别标出证据来源（`SD2`、`SD9`、`SD16`及Supplementary Note 12）
- Fig.3描述的是病例样本中的表达程序。发病前后的顺序要用有时间信息或干预的数据进一步判断。Supplementary Fig.7b的Phagocytic状态是整套标志基因的富集检验。这里的小胶质吞噬功能来自对具体基因的QTL、表达和既往实验的综合

**Fig.4 SNP解释多少AD易感性，能否预测留出的病例和对照**

![AD_2_4](/upload/md-image/other/AD_2_4.webp){:width="500px"}

- **4a 同一套欧洲病例–对照GWAS为什么估出约6%和16%**
  - 责任度（liability）可以理解为看不见的连续患病倾向。超过某个阈值就记为病例。转换到这条尺度上需要设定人群患病率$$K$$，本文主分析取5%。用EUR、AFR和EAS的病例–对照GWAS分别估计（N<sub>eff</sub>依次为329,373、14,555、8,034）。图中的点是遗传力，误差线为按标准误得到的95% CI
  - EUR的LDSC约为6%，SBayesRC约16%。SBayesRC在AFR约10%，EAS约13%，两个祖源的置信区间都较宽。单独的APOE-ε4标记变异rs429358在EUR和EAS各解释约6个百分点，在AFR约2个百分点（`SD17`、Supplementary Note 13）
  - LDSC用SNP的关联强度对LD分数做回归，按全基因组的平均趋势估计遗传力。AD有APOE-ε4这一特别强的效应，作者因此用模拟检查这种结构下LDSC会估出多少。SBayesRC用祖源匹配的LD矩阵联合拟合SNP，并以功能注释帮助区分零、小和大效应。真实数据里把rs429358单独作为固定效应，去掉它所在LD块的其他SNP，再拟合块外SNP的随机效应
- **SD18 模拟怎样检验两种遗传力方法**
  - 作者用348,494名无亲缘UK Biobank欧洲祖源个体的基因型模拟。设真实SNP遗传力为12%，约6个百分点来自rs429358，另约6个百分点来自1,000个分散的SNP，加上环境项得到责任度。责任度最高的5%被标为病例。对模拟表型重新跑GWAS并估算遗传力，重复5次
  - 模拟没有设功能注释效应，贝叶斯部分用SBayesR（可以理解为不使用注释的SBayesRC）。分别看把全部SNP当随机效应、单独拟合rs429358后排除连锁SNP、以及LDSC的结果

  | 模拟中估计遗传力的做法                                | 五次平均 |
  | ----------------------------------------------------- | -------: |
  | SBayesR，所有SNP一起作随机效应                        |    14.3% |
  | SBayesR，单独拟合rs429358，去掉与之$$r^2>0.001$$的SNP |    12.2% |
  | SBayesR，单独拟合rs429358，去掉同一个LD块内的其余SNP  |    12.2% |
  | LDSC，HapMap3的LD分数                                 |     6.9% |
  | LDSC，pan-UKB EUR的LD分数（包含rs429358）             |     6.6% |

  - 全部作为随机效应时，强效位点及其附近LD会影响联合效应的估计，模拟中有向上的偏差。LDSC在这个模拟结构下低估。把强效位点单独拟合并排除同一LD块后，结果接近设定的12%，因此作者把这个设定用于Fig.4a
  - Supplementary Fig.8用同一套EUR病例–对照结果改变人群患病率假设，横轴是$$K$$，纵轴是责任度遗传力。$$K$$从5%改为20%时，SBayesRC的估计会从约16%升到约25%。比较数字时需要一并记下患病率和所用人群
- **4b 怎么训练PGS及在留出队列里验证**
  - PGS是把一个人的SNP效应等位基因剂量乘以各自的权重后相加。可以写成$$\mathrm{PGS}_j=\sum_k G_{jk}\bar\beta_k$$，$$G_{jk}$$是第$$j$$个人的第$$k$$个SNP的效应等位基因剂量（计算时作中心化），$$\bar\beta_k$$是该SNP的权重
  - 作者用SBayesRC根据各祖源的GWAS汇总统计、对应的LD和96项BaselineLD功能注释估计联合效应，取后验均值为权重。EUR模型只用EUR权重。Multi先分别拟合EUR、AFR、EAS的效应，再在目标人群调参集对三个评分做线性加权，组合后才用于测试集
  - 每次预测一个队列前，从训练GWAS排除该队列（leave-one-cohort-out）。组合权重所用的调参个体和最后报告成绩的测试个体也分开。受评估者按本人的AD状态分组
  - 基线模型放前10个遗传PC，在此基础上再加PGS。把两种模型的解释度转换到责任度尺度后相减，得到增量$$R^2_{\mathrm{liab}}$$。例如DemGene的16.9%指加上评分多解释了约16.9个百分点的责任度变异
  - 左边是临床队列，右边是生物样本库。一个队列里EUR和Multi的两个点用线相连。图中的值是点估计，纵轴是增量责任度$$R^2$$（`SD19–20`）

| 留出测试人群       | 类型       | EUR PGS | Multi PGS |
| ------------------ | ---------- | ------: | --------: |
| DemGene，EUR       | 临床       |  16.90% |    16.91% |
| Gothenburg，EUR    | 临床       |  14.58% |    14.51% |
| TwinGene，EUR      | 生物样本库 |  10.48% |     9.77% |
| UK Biobank，EUR    | 生物样本库 |   9.99% |    10.09% |
| UK Biobank，AFR    | 生物样本库 |   8.53% |     4.97% |
| BioBank Japan，EAS | 生物样本库 |   6.41% |     6.68% |

- Multi在四个EUR队列平均约12.8%，两组临床样本的预测指标高于两组EUR生物样本库。大部分队列里两种评分接近，UK Biobank的AFR子样本中Multi更低。这个子样本的调参集和测试集合计550人，且发现GWAS以EUR为主，APOE效应和LD也随祖源变化，解读两种评分的差值时要考虑这些因素
- Supplementary Fig.9依次比较完整GWAS、仅病例–对照和仅proxy训练的PGS，横轴是DemGene、Gothenburg、TwinGene和STSA，纵轴也是同一增量$$R^2$$。proxy-only平均约9.6%，说明只用家族史也能得到预测信息。四组里完整GWAS训练的评分都较高

**Extended Data Figs.6–7 APOE之外的遗传变异能增加多少预测信息**

- **Extended Data Fig.6 在五个留出队列比较四种预测量**
  - 四根柱依次加入去掉APOE区域的PGS、ε2和ε4等位基因计数、完整PGS、以及“ε2和ε4计数＋去掉APOE区域的PGS”。去掉APOE区域时排除以rs429358为中心向两侧各5 Mb的变异，在同一个留出队列里和前10个PC的基线模型进行比较。这里的LD区域排除范围按图注记为10 Mb，Fig.4a的遗传力分析按LD块划分
  - ε4计数可按Extended Data Fig.5及UK Biobank补充方法中给出的rs429358 C等位基因核对，正文PGS方法段的等位基因写法与这两处有出入。ε2计数用rs7412的T等位基因
  - 完整PGS在这些EUR队列里的增量$$R^2$$比单用ε2和ε4计数高。在APOE计数之上再加区域外的PGS也能提高解释度。这里还包括临床与生物样本库混合来源的STSA
- **Extended Data Fig.7 看不同PGS分位中的现有病例比例**
  - 用剔除UK Biobank后训练的PGS给UK Biobank中75,092名年龄≥65岁、彼此无亲缘的EUR个体分别算完整评分和去APOE评分，各自从低到高排序。按十分位分组，另外画最低和最高1%。每根柱子是该组已有AD病例数除以组内总人数。灰柱和虚线为全样本病例比例4.77%
  - 完整PGS最低10%中有153/7,509为病例（2.04%），最高10%有1,053/7,511（14.02%），最高1%为179/751（23.83%）。最高10%的病例比例约是最低10%的7倍，也是全样本的约3倍
  - 去掉APOE区域后最高10%仍有608/7,511为病例（8.09%），显示区域外的变异也能帮助分层。完整PGS在最高与最低10%合计的极端样本中区分病例与对照的AUC为0.74，全样本为0.69。AUC衡量随机抽一个病例和一个对照时，病例得分更高的概率。这里的分组比例来自这批UK Biobank受试者的患病状态（`SD19B`）

**总结**

- 30个队列的五祖源分析找到118个显著区间，加上EUR单独分析额外检出的9个，共127个，其中48个新。母父病史的proxy与直接病例–对照估出的效应总体一致，校正后合并有助于发现更多位点。当前样本的主要统计信息仍来自EUR
- 遗传信号聚集在免疫激活、Aβ/APP处理、脂质结合和细胞黏附等过程。非AD脑表达与AD病例上调两条分析都指向小胶质细胞，SYK、DOK3、PICALM、AXL等把这些信号进一步接到免疫应答、吞噬和Aβ处理。三个神经元亚类的下调提示可能存在共享的神经元程序，APH1B提供APP加工的具体例子
- 在EUR和5%患病率设定下，联合拟合SNP并单独处理APOE-ε4后，估得SNP遗传力约16%。PGS在留出的EUR临床队列多解释约14.5%–16.9%的责任度变异，去掉APOE区域后仍保留部分分层能力

局限

- AFR、EAS等相对较小的发现和测试样本，限制了小效应位点的检出和跨祖源预测的比较。祖源分层中的队列、表型以及LD参考也有差异
- Proxy来自家族史，病例定义和样本选择会影响功效及某些相关分析。病例与对照间的脑表达差异也可能随病程才出现。共定位和MR给出候选分子机制，仍依赖参考数据、模型假设及后续实验
- 遗传力和预测解释度都要连同人群及责任度转换的患病率解释。Fig.4b给的是各队列的点估计。Extended Data Fig.7的分位病例比例对应≥65岁的UK Biobank EUR受试者

---

**几张图的串联关系**

- Fig.1先从队列和GWAS汇总统计引出三路分析。Fig.2和Extended Data Figs.2、4说明怎样从逐SNP关联得到127个区间，以及祖源和proxy各提供了什么信息
- Table 1及Fig.1两侧从区间推进到候选基因和通路。Supplementary Fig.7问平时哪些细胞高表达这些基因，Fig.3再问AD病例中哪些细胞的表达变化与遗传关联重合
- Fig.4a估计这些SNP合计解释的责任度差异，Fig.4b和Extended Data Figs.6–7检验同一批遗传信息能在留出的样本中提供多少预测和分层信息

**几个关键方法的计算细节**

- **MAGMA的同一套基因层统计可以问三个问题。** 基因层P值可以转换为$$Z_g=\Phi^{-1}(1-P_{g,\mathrm{GWAS}})$$，$$\Phi^{-1}$$为标准正态分布的分位数函数。再以基因为单位做回归，考虑基因大小、SNP密度及邻近基因由于LD产生的相关性。给每个基因放的解释变量决定这次在检验什么

  | 分析                 | 给每个基因的解释变量                                                            | 正向富集怎样读                                       |
  | -------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------- |
  | 通路或小胶质状态集合 | 是否属于该基因集，0或1                                                          | 集合内的基因整体有更强的AD关联                       |
  | 非AD脑的细胞类型     | 该细胞里的平均表达，模型中加进所在参考的平均表达作为协变量                      | 该细胞相对高表达的基因有更强的AD关联                 |
  | AD差异表达细胞类型   | 指定细胞、指定方向的$$-\log_{10}(P_{\mathrm{DE}})$$，条件分析再加跨细胞平均证据 | AD中沿这个方向表达变化更有证据的基因，有更强的AD关联 |

- **责任度尺度上的遗传力怎么来。** 先把GWAS的边际log OR变换为$$b_{\mathrm{liab}}=b_{\mathrm{logit}}K(1-K)/z$$。其中$$K$$是人群患病率，$$z=\phi[\Phi^{-1}(1-K)]$$是在患病阈值处的标准正态密度。然后用SBayesRC得到标准化基因型的联合效应向量$$\boldsymbol\beta$$，用$$\boldsymbol\beta^{\mathsf T}\mathbf R\boldsymbol\beta$$计算遗传方差，$$\mathbf R$$是SNP间的LD相关矩阵。Fig.4a的SBayesRC点估计是多次后验抽样的平均值
- **遗传力16%和PGS的16.9%各自对应什么。** 前者估计群体内遗传差异占潜在责任度方差的比例，输入是病例–对照GWAS和LD参考。后者来自DemGene的留出个体，先用别的队列估SNP权重，再看测试数据中加PGS后较基线多解释多少责任度变异。两处的人群、样本抽取和模型均有区别

| 关键步骤                              | 核对位置                                                                                                  |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| 队列GWAS、proxy效应校正、METAL合并    | Methods中GWAS analysis、Proxy-case analysis、GWAS meta-analysis，`SD1–2`，Supplementary Fig.10            |
| 精细定位及QTL共定位/MR                | Methods中FLAMES、Colocalization and Mendelian randomization，Table 1，`SD9`                               |
| 基因集条件分析及细胞表达富集          | Methods中Gene set and cell-type analyses，`SD13–16`，Supplementary Fig.7，Fig.3                           |
| APOE固定效应、遗传力模拟及PGS留出验证 | Methods中SNP-based heritability estimation、Simulation based on UKB data、Polygenic prediction，`SD17–20` |
