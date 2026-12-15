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

指导思想：
- 关于分类表：之前你是找的几篇论文里面LTR和hERV家族的对应关系，HERVarium也是关于hERV的，它里面出现的LTR都对应到hERV家族了吗？里面没有家族对应的LTR应该归到哪个家族？
  - 一是可以再去那几篇论文里找这些LTR的记录，看能否有明确对应
  - 二是根据HERVarium的LTR和internal的匹配记录去补分类表，比如HERVarium的这个位点与telescope的有hERV分类的位点高度重合，就可以把这个LTR归类？
  - 如果现在不能确定，可以先把分类表加几列，除了之前已经整合进去的，还可以记录上`在HERVarium里面出现的未能分类的`，以及`在论文word里面记述（但是由于某种原因没整合进去）的`
- 关于合并：最关键的一点**不直接排除HERVarium的位点**，因为最开始已经与rmsk对照过，所以能确保进入这一步的位点都是有依据的，所以能合并的尽量合并，合并不了的算独立位点
  - 侧翼LTR：`role=both`保留，为了避免重复计数可以归给其中一边；对于HERVarium与telescope有overlap的情况，设定一个标准来判断是合并区间还是把HERVarium的设置为soloLTR（比如如果它们同家族、长度在200bp以内就合并，重叠程度较小且序列较长就变solo，注意这只是一个简单建议，后续不一定要严格采用）
  - internal：同上面侧翼LTR，设置一个标准合并或算成两个独立的internal

gpt又找了两篇关于hERV分类的文章：
- [Human transposable elements in Repbase: genomic footprints from fish to humans](https://pmc.ncbi.nlm.nih.gov/articles/PMC5753468)
- [Current status of human endogenous retrovirus annotation](https://academic.oup.com/bib/article/27/1/bbag062/8487145)：是基于上面那篇文章做的

telescope是怎样找侧翼LTR的：
- 先按家族指定能配对的模型：`families.tsv`每行给出一个家族、一个internal模型和一组LTR模型。例如`HERVFH19-int`可以配`LTR19A`和`LTR19B`，只有表中允许的模型才进入这个家族的侧翼搜索
- 再按这个家族定窗口：默认取该家族可配LTR中最长的重复模型全长，四舍五入到100bp的单位长度，然后把internal的整体跨度向两端各扩这么远。例如LTR19A是486bp，LTR19B是580bp，所以我们参照这条规则时，HERVFH19的窗口就是两端各600bp
- 把命中窗口的同链候选都纳入：LTR只要和扩展后的区间有交集就进入候选，所以同一侧可以有多条，internal跨度中间的空档里也可能有LTR。比如原GTF中的`ERVLB4_5q31.1`，3′侧同时有`MLT2C1`和`MLT2B2`，距internal分别为3bp和631bp
- 最后检查大位点结构和冲突
  - 两个大位点发生冲突时：它用候选位点从最左片段到最右片段的整体跨度找冲突组，正反链都参与
  
  | 规则        | 具体判断                                                                                                                                                             | 处理                                                    | 原GTF中的最终位点数 |
  | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------- | ------------------: |
  | `tandem`    | 两个位点共用同一段末端LTR<br>基因组坐标，左边位点的最右一段和右边位点的最左一段都是LTR，而且起止坐标完全一样                                                         | 合并                                                    |                  24 |
  | `insert`    | 一个位点的整体跨度完全包含另一个，且两个跨度不完全相同                                                                                                               | 合并                                                    |                  19 |
  | `mergeable` | 同一冲突组里的位点方向相同                                                                                                                                           | 合并                                                    |                   7 |
  | `opposite`  | 两个反向位点的边缘只重叠了一小截<br>例如A在正链、B在负链，整体跨度重叠30bp。前面的规则未命中时，只要重叠不足100bp，就把它们合成一个位点                              | 合并，并把片段统一到主位点的链，原方向写入`prev_strand` |                  14 |
  | `largegap`  | 一个位点自己的片段之间隔得很远，又和另一个位点发生冲突<br>前面的规则都没命中时，如果A内部相邻两段的坐标差超过1,000bp，程序就从A的实际片段中扣掉与B整个跨度相交的部分 | 用`diff`从有大空档的位点扣除与另一位点跨度相交的部分    |                   1 |

  - 一组有三个及以上位点，自动规则只检查它们是否全都同链：假设同一家族有三个候选位点，整体跨度分别是A（100–200）、B（180–280）、C（260–360），如果A、B、C全在正链或全在负链，Telescope就走`mergeable`规则，把三个候选合成一个位点；如果A、B在正链、C在负链，这一组就交给人工处理
  - 自动规则无法处理时，人工可以保留原样、删除指定候选、合并，或裁掉冲突部分
  - 注：10%模型覆盖率筛的是位点的internal，侧翼LTR没有单独的10%门槛

internal的各种情况和处理：
- HERVarium先过try2的`rmsk`核验和10%模型覆盖率检验
- 同链、同模型，实际片段完全相同：计一次，直接把HERVarium的internal记录和gene_id做关联
- 端点不同，双向都≥80%：取两套实际片段的并集
- 端点不同，只有短的一方达到80%（例如100bp完全落在500bp里，两边是100%和20%）：？
- Telescope把几段归为一个位点，HERVarium分开记录：沿用try2的一对多覆盖规则
- 一条HERVarium横跨两个Telescope位点，但只和一个高度吻合（例如`HERVFH19_1p36.23a`与HERVarium双向覆盖88.8%和100%，同一条HERVarium记录还碰到`HERVFH19_1p36.23b`的45bp）：直接合并成一个位点/保留telescope记录
- 一条HERVarium横跨两个Telescope位点，但两段都高度覆盖，`rmsk`又支持两段能接续（例如`MER41_4q13.1b/c`相隔67bp，但`rmsk`沿负链读是632–6495接6496–7187，两行的重复片段ID也相同）：直接合并成一个位点/保留telescope记录
- 一条HERVarium横跨多个Telescope，两边覆盖率都不高，或多对多：手动复核？
- 一条Telescope对应多条HERVarium：沿用try2以telescope为准
- 坐标高度重叠，但模型或链不同（`HERVEA_1q41`与HERVarium的internal坐标完全相同，后者叫`HERVE-int`，项目`rmsk`在这里支持`HERVE_a-int`）：家族以rmsk的注释为准后合并两位点/直接把与rmsk不符合的去掉
- HERVarium有一条独立internal：如果落在已有位点的空档里，就按家族检查，能证实是同一internal的接续片段就并入，否则按独立候选筛选；独立新增internal必须通过`rmsk`核验且模型覆盖率≥10%

LTR先找重叠，再补侧翼：
- 同链、同模型、同坐标且都是对应同一internal的侧翼LTR：计一次
- HERVarium叫solo，telescope把这个完全相同的链作为侧翼（例如`ERVL_5q22.2`的`MLT2B1`，距internal 215bp，HERVarium报solo，Telescope已把同坐标的它收入侧翼）：沿用telescope
- 同角色、同链同模型，端点有差异（例如`ERV316A3_1p36.33`的`LTR16C`，HERVarium的solo多13bp，项目`rmsk`的精确边界与Telescope一致）：？
- 原solo与已有侧翼几乎一样，但多出一截
- internal同侧有几条不同的LTR：同一侧允许多个LTR片段。每条候选单独按Telescope的侧翼规则筛选，通过且归属到该位点的片段分别写为`exon`
- 侧翼LTR指向的internal被过滤：先查HERVarium原来指向的internal，如果它已经并入一个明确的`gene_id`，而且LTR和它的配对仍满足家族、同链和窗口条件，就挂到这个位点；如果原internal被筛掉，或者横跨多个位点、找不到唯一归属，就拿这条LTR本身去查附近保留下来的internal，只有一个合格目标就挂给它，同距时按前面说的共享情况处理；一个合格目标都没有，LTR自身通过核验的话，就按独立LTR收录
- 部分重叠的solo LTR：两段solo LTR，一段长100bp，一段长300bp，共有15bp，就按较短的那段算，重叠比例是15÷100＝15%\<20%，用完整坐标收录；如果共有30bp，比例就是30%，这种超过20%且无法归并的情况，是合并还是作为两个位点？
- 同一条LTR可以给两个internal作侧翼（例如chr4的`MLT1A0`，两边都符合条件，距离都是0bp）

---

直接假设写一套实际合并的代码，按执行的顺序告诉我有哪些判断分支，比如你第一步是rmsk检验，检验之后要怎么判断，是先检验链方向、坐标还是模型，有不同时再怎么判断，最后给我呈现一个树状图，有需要特殊说明的再单列出来：

- 每条HERVarium记录先过`rmsk`：
  
  | 实际停在哪一步                          |   internal |         LTR |
  | --------------------------------------- | ---------: | ----------: |
  | 坐标处没有四类ERV的`rmsk`命中           |      2,709 |      16,100 |
  | 有坐标交集，但没有同链命中              |        138 |         329 |
  | 同链有其他模型，候选自己的模型只在反链  |         32 |          45 |
  | 同链有命中，但模型对不上                |      9,686 |      63,804 |
  | 同链同模型，但LTR的ERV大类不符          |          — |          18 |
  | 只有一条合适的命中，双向覆盖不到80%     |      3,045 |      32,261 |
  | 有多条命中，但拼不齐候选的两个端点      |      3,943 |       5,424 |
  | 两端能对齐，但中间有重叠或间隔超过200bp |      2,162 |       8,371 |
  | 基因组区间能接，但模型总长或顺序对不上  |        711 |       3,775 |
  | **核验失败合计**                        | **22,426** | **130,127** |
  | **通过，单条精确命中**                  | **14,169** | **346,131** |
  | **通过，单条近似命中，双向≥80%**        | **10,539** |  **72,403** |
  | **通过，多条命中可以拼齐**              |  **1,721** |  **10,435** |
  | **核验通过合计**                        | **26,429** | **428,969** |

- 通过`rmsk`的26,429条internal：以下说明中，每条HERVarium记录标为`H`，telescope记录标为`T`

  ```
  对每条H，找与它同链、且实际internal exon有交集的Telescope位点
      → 0个：14,208条；1个：12,105条；2个：115条；3个：1条
  先记下与H同模型、已知大类和家族相容、且双向覆盖都≥80%的T
  再按以下条件确定归属
  IF 几条H各自只碰同一个T、各自至少80%落在该T上，
    且它们合起来覆盖该T实际internal的≥80%             [5,460]
      → 这几条H都指向该T的gene_id
  ELIF H只有一个双向≥80%的合格T                         [3,585]
      → H指向这个T的gene_id
      → 其中实际片段相同1,685条，T完全包住H 518条，
        H完全包住T 486条，两边各多一截82条，
        H覆盖T内部空档814条
        └─ 814条优先计入“覆盖空档”这个分支
  ELIF H只碰一个T，H的全部坐标都已被T覆盖，
      而且H选中的rmsk记录也是T命中的记录               [2,177]
      → H指向这个T的gene_id，计数坐标用T原片段
      → 即使T被H覆盖的比例不足80%，此处也只计一份
  ELIF H与某个反链T的internal或其中一条exon
      模型相同，且双向覆盖都≥80%                        [25]
      → 计数只写原Telescope片段，保留原方向
      → H在这里不另建计数位点
  ELSE                                                  [15,182]
      → 进入独立新增判断
      → 包括碰到一个T但模型不同200条、覆盖不足759条，
        碰到两个T但均未达标39条、碰到三个但均未达标1条，
        以及没碰同链T internal、也没命中上面反链条件的14,183条
  ```

  上面指向旧ID的11,222条，接着执行这个判断。多出的碱基就是`H坐标减去目标T已覆盖的坐标`

  ```
  IF H没有多出任何碱基                                  [8,541]
    → 计数写T原片段，记录H对应的旧gene_id
  ELIF 多出的碱基碰到了别的实际片段                        [85]
      IF 碰到另一条Telescope internal                     [39]
          → 计数写两个旧位点的原片段
          → 这条H仍指向已选中的旧ID，它多出的碱基本轮写入0bp
          → 其中1条还检出了两个旧位点的接续证据，本轮仍用两个旧ID
      ELSE，碰到Telescope的LTR片段                         [46]
          → 计数写原internal和原LTR
          → 这条H仍指向旧ID，它多出的碱基本轮写入0bp
  ELSE                                                   [2,596]
      → 实际计数坐标 = T原片段 ∪ H原片段
      → 使用T的gene_id
  ```
  
  例如`MER41_4q13.1b/c`的HERVarium记录对应到`c`，但多出的片段碰到了`b`，所以这轮写入了`b`和`c`各自的原片段。HERVFH19_1p36.23a/b那条在第1步就因多段`rmsk`命中的间隔或重叠不合规而停止

  ```
  IF 入选rmsk命中的模型覆盖bp ÷ 模型全长 < 10%           [9,761]
      → H不建新位点
  ELSE                                                   [5,421]
      IF 与另一同链元件的实际重叠bp > 较短者长度的20%      [395]
          → 这条H不写入新增计数位点
          → 原计数片段照录，H整段坐标保留在逐条记录表
      ELIF 有同链重叠，但比例≤20%，且双方各有rmsk证据      [47]
          → H用完整坐标新建gene_id
      ELIF 没有实际重叠，H完整落在旧gene的空档中            [7]
          → H用完整坐标新建gene_id
      ELSE，没有同链实际片段重叠                         [4,972]
          → H用完整坐标新建gene_id
  ```

- 上面进入独立新增判断的15,182条internal：
  
  ```
  IF 入选rmsk命中的模型覆盖bp ÷ 模型全长 < 10%           [9,761]
      → H不建新位点
  ELSE                                                   [5,421]
      IF 与另一同链元件的实际重叠bp > 较短者长度的20%      [395]
          → 这条H不写入新增计数位点
          → 原计数片段照录，H整段坐标保留在逐条记录表
      ELIF 有同链重叠，但比例≤20%，且双方各有rmsk证据      [47]
          → H用完整坐标新建gene_id
      ELIF 没有实际重叠，H完整落在旧gene的空档中            [7]
          → H用完整坐标新建gene_id
      ELSE，没有同链实际片段重叠                         [4,972]
          → H用完整坐标新建gene_id
  ```

- 通过`rmsk`的428,969条LTR：

  ```
  对每条H，先找与它同链、同模型、同大类且双向覆盖≥80%的旧LTR
      → 若有唯一同坐标的对象，优先选它
      → 若双向80%未达，但H完整落在一条同模型旧LTR里，
        且双方命中同一条rmsk记录，也认作同一条LTR
  IF 找到唯一对应的旧LTR                                 [9,719]
      IF H与旧LTR的坐标完全相同                          [8,211]
          → 计数写一份旧坐标
          → 其中原solo 1,418条，原侧翼6,793条
      ELIF H全部落在旧LTR坐标内                             [612]
          → 计数写一份旧坐标
          → 其中原solo 181条，原侧翼431条
      ELIF H原来是solo，且超出部分缺同一LTR的rmsk支持        [207]
          → 计数写旧侧翼坐标，超出部分写入0bp
      ELIF H超出的部分碰到已有实际片段                      [255]
          → 计数写旧侧翼坐标，超出部分写入0bp
          → 211条碰旧LTR，43条碰旧internal，1条碰新收录的internal
      ELSE                                                 [434]
          → 取H和旧LTR的坐标并集，计一份
  ELIF 没碰到同链旧LTR，但找到反链、同模型且双向≥80%的旧LTR   [3]
      → 计数写旧LTR的原坐标和原方向，H不另写一份
  ELSE                                                  [419,247]
      → 进入下面的归属判断
      → 其中418,985条没碰同链旧LTR，218条碰到多段但无唯一匹配，
        33条模型或大类不同，11条覆盖不足
  ```

- role=both单独沿这棵树看一次：这里取的是上面数据里的`both`子集。主染色体有1,139条，283条没通过`rmsk`，余下856条

  ```
  IF 没有任何一个最终gene_id符合侧翼条件                     [645]
      → 全部用独立gene_id写入

  ELIF 只有一个原指向有效，或重找后只有一个目标有效           [181]
      → 176条对应已有侧翼，3条把LTR新增到目标gene_id
      → 2条虽找到目标，但实际重叠>20%，LTR坐标未写入

  ELIF 两个或更多有效原指向，换算后都是同一个gene_id           [20]
      → 18条在该gene_id下计一份
      → 2条实际重叠>20%，LTR坐标未写入

  ELIF 有效指向分属不同gene_id，最近距离只有一个最小值          [3]
      → 两边的关系都保留，LTR只写到最近的gene_id

  ELSE，有效指向分属不同gene_id，最近距离并列                  [7]
      → LTR单独建一个计数ID，保留它与各internal的关系
  ```

- 最后写出了437,255个计数ID，即14,203个Telescope原位点、5,026个新增internal位点和418,026个独立计数的LTR位点，其中含7个共享LTR



##### try4

能不能综合一下telescope找internal/侧翼LTR和HERVarium找soloLTR的方法，自己从rmsk里重新构建：根据telescope选internal+侧翼，他的规则中不太合理或者过于复杂的我们改一下；然后HERVarium就只借鉴soloLTR的筛选部分，不再把HERVarium和telescope的internal和侧翼LTR合并。主要思想就是我觉得telescope的选internal+侧翼方法比较好，但缺点是没考虑soloLTR，所以现在给补上

仿照Telescope的总体流程：
- **根据重建好的分类表取片段**
  - Telescope按`families.tsv`一个家族一个家族地跑。比如`MER41-int`能配`MER41A`、`MER41B`或`MER41C`，就从`rmsk`取这几个模型的片段，后面再看哪些片段属于同一个位点
  - 我们也按模型名从`rmsk`取片段。分类表里记是internal还是LTR、属于哪个大类，以及能配哪些模型。`ERV1`、`ERVK`、`ERVL`和`ERVL-MaLR`都做
  - 把HERVarium发布表里`role=solo`的记录按模型名数一遍，分类表里加上来源和条数，原先没列到的模型也补进去。同一个LTR模型在别的位置也能配上internal，具体哪一条是solo还是用我们自己的`rmsk`判断。已经确定是LTR但配对资料还缺的，先留在表里
- **把同一条序列的碎片拼起来**
  - Telescope先把同染色体、同链且相隔10个碱基以内的internal直接拼起来。第二轮放到2,500个碱基，才看模型位置能不能接。它找侧翼时直接用`rmsk`里的各条LTR片段。HERVarium会先拼同染色体、同链、同模型且相隔不超过100个碱基的LTR片段
  - 我们两种片段都看模型位置能不能接。同染色体、同链、同模型的片段沿5′到3′排，相邻两段的模型起点和终点都要往后走。比如第1–400位后面能接第401–900位，如果后面又从模型开头命中，就各留一段。internal最多隔2,500个碱基，LTR最多隔100个碱基。拼完还是记各段的原坐标，中间的空档留着
- **给internal找两侧能配的LTR**
  - Telescope取这个家族能配的最长LTR模型的全长，四舍五入到整百，再把internal的范围往两边各扩这么远。同链、模型能配的LTR只要和扩展区间相交就收进来，所以同一侧可以有多段，internal空档里的片段也可能被收进去
  - 我们沿用这个家族距离。两段要同染色体、同链、同大类，而且模型在分类表里能配上。整条LTR都要在internal整体范围的一侧，两个最近端点的间距在家族距离以内。正链左边是5′侧，负链右边是5′侧，另一边是3′侧
  - 所有internal先过一遍，配得上的每一对都记在表里，留两边的编号、模型、坐标、在哪一侧和隔多远。后面再补internal的模型覆盖率和最后的归属
- **筛internal，再定侧翼归属**
  - Telescope把internal各段命中的模型长度直接相加，再除以模型全长，默认要求达到10%。这个门槛只筛internal。同一侧收进来的几段LTR没有再检查模型能不能接，也没有最低模型覆盖率
  - 我们也用10%，模型上重复命中的部分只算一次，再除以模型全长。比如1,000个碱基的模型，两段各命中70个，其中50个是重复的，实际只覆盖90个，也就是9%。达到10%的都可以建位点，两侧都有、只有一侧或者只有internal都收录。低于10%的保留原坐标、覆盖率和配对记录
  - 同一侧可以收多段，每段都要先符合前面的配对和距离条件，再沿模型把能接的段接起来，写注释时仍然逐段写。同模型直接看模型坐标，不同模型要先对到同一个参照才能比较。如果同一侧还剩几串互相接不上的，按最近端点的间距选唯一最近的一串。并列就只留配对记录，这一侧暂时不定。LTR模型覆盖率只记下来
  - Telescope找侧翼时也允许两个位点用到同一段。如果左边位点最后一段和右边位点第一段都是LTR，且起止完全相同，`tandem`会把两个位点合并。这是在逐家族构建时做的，最后才把各家族的结果放到一起。原表就有`ERVL_6q16.1a`和`HERVL_6q16.1a`共用一段`MLT2B3`
  - 我们也允许共享，两边都符合条件并收录了同一段，就各自保留位点编号，在配对表里记各是哪一侧。共享段沿用`try3`等距时的做法，单独给一个计数编号，实际坐标只写一份
- **按实际命中的片段判断重叠，再写注释**
  - Telescope按位点的整体范围找冲突，正反链一起看。两个位点除了`tandem`，还有整体范围包含时的`insert`和同链时的`mergeable`，都可能合并。三个及以上的冲突组只尝试同链合并
  - 上面的规则都没命中才看`opposite`，再看`largegap`。`opposite`是两个反链位点的整体范围相交不到100个碱基，Telescope会把两处合并，片段跟着保留位点的链走，原链记在`prev_strand`里。`largegap`是其中一个位点的相邻片段相隔超过1,000个碱基，会从这个位点的实际片段中扣掉另一个位点的整个跨度
  - 我们看的是实际片段。一个位点落在另一个的空档里，实际片段没碰到，两个都保留。不同的片段确实有重叠，先保留原坐标，记位点、模型、链、整体范围和实际重叠多少个碱基。确定是同一份实际命中的只计一次
  - 前一稿只说了按实际片段判断，这次把两种特殊情况先标一下。反链且整体范围相交不到100个碱基的标`opposite`，整体范围相交且有一处片段间距超过1,000个碱基的标`largegap`。两种都记实际重叠多少，只有整体范围相交就记0。改链会影响按链计数，按整个范围扣片段也可能把空档里的命中扣掉，所以这轮按原来的链和坐标写
  - `gene`写每个计数编号的最外层坐标，`exon`逐段写实际命中的区间。共享段只写在自己的计数编号下，哪两个位点共用它在关系表里查

**找solo LTR**：
- HERVarium先从RepeatMasker的`LTR/ERV`类里取片段，按模型名里的`-int`和`internal`排除内部序列，再拼相近的LTR片段。它自己的关联表默认从internal两端各找200个碱基内最近的一条，要求同染色体、同链、同大类。没有被选中的标`solo`，标的时候没有再筛最短长度或最低模型覆盖率，之后才做LTR内部分段
- 我们从已经拼好的LTR逐条查。分类表里查不到能配哪个internal的，在表里记缺配对资料。资料查得到的，直接看上面从`rmsk`生成的位点配对表
  - 能配上internal就记对方的编号、坐标、距离和模型覆盖率。比如只配上一段覆盖率6%的internal，也记旁边有内部残段。有配对但最后没分配的，照样留这条关系
  - 分类表里有可查的配对资料、位点配对表没找到能配的internal、而且实际片段还没计过，这三项都满足才单独写成一个solo LTR位点。`gene`写整条的范围，`exon`写各段实际命中的坐标
- 长度和模型覆盖率只作记录。长度数基因组上实际命中的碱基，空档不算。模型覆盖率用去重后的模型命中长度除以模型全长

##### try5

[Hervdb](https://datadryad.org/dataset/doi:10.5061/dryad.6t1g1jxf6)

**Hervdb是怎么建的**
- 三种方法分别找片段：`DIGS`拿已知的逆转录病毒蛋白去基因组里找还能认出的编码片段，`RetroTector`按前病毒的结构找位点，另外从`RepeatMasker`的`rmsk`表取用`Repbase`模型标出来的长末端重复类片段，里面也有内部序列。短片段和独立的末端重复序列主要由第三种方法补进来
- 先在各来源内部把片段拼成位点：例如`DIGS`找到的几段编码序列，会结合距离、排列、谱系和两端结构来归组，得到17,806个位点。再比较不同来源的位点，把交集长度分别除以两个位点的全长，据此判断两条记录是否指向同一处插入。归在一起后仍可查到各来源原先怎么标
- 分类时核对以前的名字和代表序列，主要用逆转录酶序列来比较谱系。缺少这段序列时，再看其他编码片段、结构和已有分类证据。能定到哪一级就记到哪一级，旧名和有分歧的分类也保留下来

[dryad_HERVdb_08062026.xlsx](https://datadryad.org/downloads/file_stream/4920050)：一行是一个位点，共513,487条，全部用`hg19`坐标。`type`分三种
- `High-Support ERV`（8,617条）保留了较多前病毒结构，有多种注释证据支持。原表里有846条未填谱系
- `Low-Support ERV`（49,713条）多是只认出一部分前病毒序列，或只有一个来源支持。其中48,546条只由`Repbase`支持，31,044条未填谱系
- `LTR`（455,157条）是作者单独列出的长末端重复序列。其中447,428条只由`Repbase`支持，332,540条未填谱系

每行有一个位点编号`locus_id`，记录参考基因组版本、染色体、正负链、整个位点的起止和长度，起点从1数。`RE_name`留各来源里的名称，有多个时用逗号隔开。`taxonomic_assignment`记能确定到哪一级，有的只到大类，有的能定到具体谱系，混合来源也会标出。另有标准名`missillac_id`、旧名和旧名来源，三列分别记三种方法有没有支持这条记录。作者另有表记录位点别名和末端重复序列的归属

**HERVdb不会区分一个大位点里面的internal和侧翼LTR（一个位点里面的多个exon）**，在GitHub的另外一张关联表中能标出部分位点的5′或3′侧是什么LTR模型
- `HARLEQUIN_6p21.31`与`RBRT185912`的外边界完全一样，都是5,947个碱基，但我们只计实际命中的5,569个。把整段写成一条，就会把中间378个碱基也拿来计数。长读长转录本的外显子只落在空档里，也会被算作与这个位点有重叠
- `HERVW_15q21.2`与`RBRT392656`起点一样，跨度分别是3,443和10,215个碱基。`HML3_1q32.1b`连谱系都对得上，两边跨度仍是5,470和14,609个碱基。直接换成更长的一段，原本在边界外的读段也可能算到这个位点
- `RBRT469702`单独列作`LTR`，与我们`MER61_21q21.1a`的3′侧翼`MER61D`整段重合（391个碱基）。原表有947条`LTR`和我们归在含内部序列位点下的末端重复片段达到双向80%重叠，其中932条明确归到了5′或3′侧。若把这些记录再补成独立位点，同一片段就会归到两个计数编号，读段的分配也可能变。我们的独立末端重复序列里也有8,988条原先在HERVarium标作侧翼

**和我们现有注释有多少对得上**：用`try3`实际输出的计数片段表与Dryad原表比较，用参考基因组之间的转换链换坐标
- 有489,005条能连续、唯一、全长地转到`hg38`主染色体，其中高支持8,215条、低支持45,550条、单列的末端重复序列435,240条
  
  比较时要求同染色体、同链、同类型。高、低支持的前病毒条目都和我们的含内部序列位点比，单列的末端重复序列和我们的独立位点比
  
  碰到实际片段是指至少重叠1个碱基；双向80%按两边各自的整个位点范围算，例如500个碱基全部落在1,000个碱基里，短的一边重叠100%，长的一边只有50%

  | 从我们这边数                         | 含内部序列（19,229个） | 独立末端重复序列（418,019个） |
  | ------------------------------------ | ---------------------: | ----------------------------: |
  | 实际片段与对方同类记录有重叠         |        18,626（96.9%） |              394,069（94.3%） |
  | 双方范围各重叠至少80%                |        10,466（54.4%） |              275,253（65.8%） |
  | 两端坐标完全一样                     |         5,840（30.4%） |              232,164（55.5%） |
  | 一一对应且大类明确的记录中，大类相同 |   7,215/7,292（98.9%） |        77,918/81,913（95.1%） |

- 我们的大多数位点都能找到同类重叠，含内部序列的位点边界差得更多。用实际片段代替我们的整个跨度再算，含内部序列达到双向80%的降到8,854个（46.0%）。两端坐标完全一样的5,846对前病毒记录里，3,790对（64.8%）在我们的计数片段中仍有空档
- 从Hervdb那边数，达到双向80%的比例是高支持55.1%、低支持13.1%、单列的末端重复序列63.3%。拿`try2`的计数注释复算，前两类四舍五入后相同，第三类是62.6%
- 大类一致率只看双向80%下能一一对应、两边都定了大类的位点。把`ERV-1`、`ERV-2`、`ERV-3`及相应的衍生重复与我们的`ERV1`、`ERVK`、`ERVL`对照，独立末端重复序列的3,995条分类分歧中有3,994条是`MER21A/B/C`。这些位置能对上，我们按`rmsk`记为`ERVL`，Hervdb归到`ERV-1`，按大类汇总时会算到不同组

**命名方式可以借鉴什么**
- Hervdb把数据库编号和标准名分开记：例如`RBRT14212`是数据库编号，`ERV-2.Beta.K.HML3-63`是按Missillac规则写出的标准名，来源名`HERV-K(HML3)`另存。标准名里的`ERV-2`表示第二大类，`Beta`、`K`、`HML3`从演化组逐级写到谱系，末尾的`63`指这次插入。同一谱系的不同插入各用一个号，不同物种若保留了共同祖先的同一次插入，可以共用编号。染色体、坐标、链和物种单独记
- 能确认与旧名对应上，就尽量先留旧编号，再给其他位点分新号：例如`ERVE-4`在Dryad里写作`ERV-1.Gamma.Eta.E-4`，后来写成`ERV-1.Eta.E-4`，末尾仍是`4`。[编号规则](https://doi.org/10.1093/nar/gkag1213)
- 只确定到大类的可以写`ERV-1-32228`：`ERVR-1.Gamma.Eta.HQ-89`里的`ERVR`表示由内源性逆转录病毒衍生的重复序列。Dryad把独立的末端重复序列用`(LTR)`标在标准名末尾，例如`ERV-1.Unclassified.MER4-2(LTR)`，混合来源的可写成`Mosaic-15(LTR)`。完全定不了谱系也有位点编号，例如`RBRT10`的标准名是`NA`，来源名仍记`LTR33B`
- 我们可以学它**把固定编号和看得出家族的名字分开**：每个计数位点按同一套办法给编号，另记能确定的家族和结构。位点对照表里保留Telescope旧名，能确认是同一个位点的再挂上Hervdb的编号和标准名。以后补到更细的分类时继续用原来的计数编号。比如`RBRT100023`在Dryad里的标准名是`NA`，后来补成`ERV-2.Beta.K.HML.2-805`，独立末端重复序列的结构另有一列


##### final

问题：
- 你之前要求internal/LTR在模型上能接续，但hERV序列有时是作为重复或倒序插入到基因组中的，这种情况下也是合理的；如果考虑到这种情况，你觉得是否还有无必要要求接续（即使telescope也要求internal接续）
- 关于“模型覆盖度取并集”：首先要明确telescope对模型总长的计算方法（是否也是用你之前跟我说的正链`repEnd − repLeft` 负链`repEnd − repStart`），按照上条说的重复或倒序的情况，这时取并集就不太合理，因此可以沿用telescope的方法直接相加
- 之前你找soloLTR时设置了一些筛选条件，有一个是说“和覆盖率低的、已经被排除的internal配对的LTR也排除”，这个不太合理，应该也算solo，因为如果模型覆盖率太低，就说明这个internal更类似于“残片”，与它对应的LTR就应算成solo；（其它的筛选条件我没跟导师说，因为我也没细看），大概意思就是说可以直接从rmsk中（根据大类为ERV1/L/K和malr？）提取LTR，只要没算成侧翼LTR的，就都可以算soloLTR，然后可以根据长度设置一个cutoff来过滤（比如≥50bp）

改进：
- 重复或倒序确实可能发生，但不宜取消较远internal片段的接续检查：telescope会直接合并同模型、同链、基因组间隔小于10bp的internal片段，接续主要针对10bp以上的片段；telescope的做法只要求模型终点向前，不要求前片段的终点和后片段的起点连续
- 模型覆盖率直接相加，不取并集
- 把短internal（未通过模型覆盖率筛选的）配对的LTR纳入solo
- solo LTR直接取自rmsk中`repClass=LTR`且大类为ERV1、ERVK、ERVL或ERVL-MaLR，之后用分类表的`region`区分internal和LTR，LTR就是取`region=ltr`的行
  - 按相邻LTR拼接规则进行组合
  - 去掉已经分配给最终收录internal的LTR
  - 剩余LTR实际命中长度并集≥50bp，作为solo LTR收录
- gpt建议的改动：
  - 如果LTR整段位于同一个internal候选的两段实际片段之间，就从这个候选的侧翼列表里移除：我觉得没啥必要，只要这个LTR两段的internal能和它配对，那么不是非标准的LTR-internal-LTR也可以，这个LTR有可能只是恰好插入进来了，尤其是Telescope允许这种情况的情况下
  - 不允许共享LTR：我们**允许共享LTR**
  - **反链片段只有跨度相交时，保留各自的原链**（telescope的insert规则可以在一个位点的跨度包含另一个位点时合并二者，合并后，片段统一改为主位点的链），我们先比较两边实际片段，如果两个候选互为反链，实际片段交集为0bp，就保留两个计数位点和各自的原链：采纳（把链方向相反的A和B变成两个位点）
  - **相邻LTR先检查模型接续，拼接后保留实际片段**（HERVarium对同染色体、同链、同模型的LTR，只要相交或间隔≤100bp，就把它们并成一段连续区间），我们把在模型上的起点和终点都要向前推进的算成同一条LTR，用同一个`gene_id`下的多个`exon`保存实际片段，否则单独算作不同位点
- 拼接后的同一条LTR，只有部分片段被分配给internal（例如chr1的`LTR37B`两段在模型上可接续。Telescope的窗口为500bp，两段距`LTR37-int`分别为326bp和658bp，只有前者被选中）：能不能先拼LTR，再把拼起来后的LTR给划到internal位点？
  - 先把同染色体、同链、同模型、间隔≤100bp且模型坐标接续的片段拼成一条LTR。搜索侧翼时，只要这条LTR的任一实际片段命中Telescope窗口，并且模型配对成立，就把整条LTR归给该internal

关于分类表：只从HERVarium里找候选LTR与hERV家族对应关系，再用论文核验，不用“复核同染色体、同链、同UCSC repFamily和0–200bp间隔，并要求internal和LTR各自至少50%的区间被`rmsk`同名同链片段覆盖”这个比较复杂的操作了
- 直接从HERVarium发布表的`locid`和`ltr5_name`、`ltr3_name`提取模型对，再查Kojima表4、Sinitsyn附表和Vargiu正文及附表。至少一篇明确支持对应关系，就收录该候选
- 有一些奇怪的例子：HERVarium中有`THE1D-int`–`THE1D`这样的配对，然而Kojima和Sinitsyn的分类表把`THE1D`列在代表internal模型`THE1-int`下，如果只用前面的规则看配对，这个配对就不会被计入。“HERVarium确实报了侧翼、internal与LTR只差一个`-int`后缀、统一表又未收录”这种情况只有这一例，但又一些只差最后一位字母的例子：

  | HERVarium报出的配对 | 侧翼关联数 | 论文支持的其他internal模型           |
  | ------------------- | ---------: | ------------------------------------ |
  | `MLT-int–MLT1A`     |         36 | `MLT1-int`、`MLT1F-int`、`MLT1H-int` |
  | `THE1D-int–THE1C`   |         21 | `THE1-int`                           |
  | `THE1D-int–THE1B`   |         15 | `THE1-int`                           |
  | `MLT-int–MLT1B`     |         13 | `MLT1-int`                           |

关于相邻片段的组合：
- 相邻internal：当前流程直接调用Telescope原版`stage3`

  | 基因组间隔  | 当前流程和Telescope原版                                                              |
  | ----------- | ------------------------------------------------------------------------------------ |
  | 重叠或0–9bp | 直接归为一个internal候选<br>即便两段重复命中同一模型区间，或沿元件方向倒序，也会合并 |
  | 10–2,499bp  | 沿元件的5′→3′方向，如果后段的模型终点更靠后，就放进同一个位点<br>反之分为不同位点    |
  | ≥2,500bp    | 分为不同位点                                                                         |

- 相邻LTR：HERVarium按同染色体、同链、同模型，重叠或间隔≤100bp就合成一个连续BED区间，我们额外要求沿元件方向，后一段的模型起点和终点都向前推进（后段起点大于前段起点，同时后段终点大于前段终点）
  
  | 例子                                                 | HERVarium               | 当前流程                                     |
  | ---------------------------------------------------- | ----------------------- | -------------------------------------------- |
  | chr1两条负链`MSTA`，隔80bp，都命中`1–428`            | 合成一个连续区间        | 保留两条LTR                                  |
  | chr3两段正链`MLT2A1`，隔38bp，命中`1–372`和`373–444` | 合成一个486bp的连续区间 | 算成一条LTR位点，写两条`exon`，实际命中448bp |

需要讨论的地方：
- 相邻internal/LTR的合并处理：internal只要求后段终点靠后，LTR同时要求起点和终点
  - internal通常更长，中间可能插入其他重复元件，允许跨越较大的间隔有其合理性。LTR本身较短，距离限制过大容易把不同LTR拼在一起
  - 存在一种情况：相邻LTR虽然起点和终点都向前，但重复覆盖了几乎整个模型
- 先拼接LTR再给internal找侧翼？
- Telescope会校正模型总长：同一个模型在`rmsk`的不同记录中，计算出来的模型总长并不一定相同。Telescope会对同名模型的所有记录计算模型总长，取出现次数最多的那个值，然后根据这个总长重新调整每条记录的模型坐标
  
  例如chr4负链的两段`MER41-int`，基因组间隔67bp

  | 片段   | 原始模型坐标 | Telescope校正后 |
  | ------ | ------------ | --------------- |
  | 第一段 | 632–6,495    | 82–5,945        |
  | 第二段 | 6,496–7,187  | 5,254–5,945     |

  原始模型坐标恰好首尾相接，校正后，两段的模型终点都变成了5,945，因此不满足终点向前推进的条件
  - Telescope取模型总长众数作为覆盖率分母，可以继续保留
  - 但根据众数强制平移所有模型坐标，需要重新评估
- 之前找分类表的时候我们是从HERVarium中找配对关系，再去论文里核对，但HERVarium的配对关系并不全

  | 大类      | 最终internal位点 | 所属模型没有任何LTR配对 |      比例 |
  | --------- | ---------------: | ----------------------: | --------: |
  | ERV1      |           10,118 |                      99 |      1.0% |
  | ERVK      |              841 |                       0 |        0% |
  | ERVL      |            8,659 |                       0 |        0% |
  | ERVL-MaLR |           17,995 |                  15,923 | **88.5%** |

  - 考虑从论文/Dfam中直接补入
- telescope计算模型覆盖率时，会把覆盖率保留一位小数，再判断是否达到10%，这样就是把9.几的也算了进去：直接改成正常的10%判断

能否从telescope作者的论文GitHub仓库中找到一些线索：之前找的是hg38注释的GitHub仓库以及论文，但实际上只有[HERV_rmsk.hg19.v1的README](https://github.com/mlbendall/telescope_annotation_db/blob/master/builds/HERV_rmsk.hg19.v1/README.md)解释了部分原因
- 为什么相邻internal要分成两个距离范围处理
  - 间隔小于10bp：作者认为两段原本可能属于同一个位点，只是RepeatMasker在比对过程中未能继续延伸，导致原本连续的区域被拆成了两条记录。因此直接合并，不再检查模型坐标
  - 间隔10–2,499bp：作者认为一个原本连续的hERV可能被其他序列插入打断，尤其是其他逆转座元件的插入。因此对于距离较远的两段，还要检查它们在模型上的排列顺序是否合理，但作者没有进一步解释为什么具体实现中只要求模型终点向前推进
  - 为什么偏偏是2,500bp：在hg19.v1中，这个阈值是10000bp（“大致相当于一个前病毒的长度”），但后来在现在用的v2中改成了2500bp，作者没有说明为什么选择2,500bp，也没有提供不同距离阈值的比较结果
- 为什么要校正RepeatMasker的模型坐标
  - 作者给出的理由和我们之前推断的相同：从UCSC下载的`repStart`、`repEnd`和`repLeft`计算出来的同一模型总长有时并不一致，因此需要先估计一个统一的模型总长，再对每条记录进行校正，新版沿用了这一思路，具体使用模型总长的众数
  - 作者没有进一步解释：为什么优先相信距模型末端的剩余长度？为什么选择平移整段模型坐标？校正后模型起点/终点出现负数应该如何处理？是否评估过校正对片段拼接的影响？
- 为什么使用最长LTR模型的长度作为侧翼搜索窗口
  - 作者希望通过调整侧翼搜索距离，尽可能多地识别出两侧都有LTR的典型前病毒结构，同时避免向外搜索过远
  - 早期版本为不同家族单独指定侧翼窗口；新版改为自动计算，取该internal可配对的最长LTR模型长度，四舍五入至100bp
  - 但是，最长LTR模型长度是否是最合适的窗口、为什么取整至100bp，作者没有提供专门的比较实验
- 为什么要对共享LTR、嵌套和反链等情况进行合并
  - 原论文和早期README都提到，通过前面步骤得到的位点还需要检查结构是否合理。对于不符合典型前病毒结构或与其他位点冲突的记录，作者利用IGV进行人工检查和修订
  - 解释了为什么需要处理结构冲突，但没有逐条解释新版自动规则的生物学理由，比如为什么两个internal共享末端LTR时就应该合并？为什么一个位点的跨度包含另一个位点时就应该合并？为什么反链位点跨度重叠小于100bp时可以合并？为什么合并后可以统一修改所有片段的链方向？
- 作者专门写了一个程序来检查分类表是否遗漏了相关LTR：提取同一模型已经拼接好的internal，分别向internal左侧和右侧外扩500bp，搜索同链的LTR模型；之后分别统计某个LTR模型出现在internal两侧和仅出现在一侧的位点数量，逐步增加考虑的LTR模型，查看两侧都有LTR、单侧有LTR和完全没有LTR的位点比例如何变化
  - 当然，作者没有规定只要双侧出现多少次就自动把配对加入分类表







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
  - 如果存在`NH`标签（记录比对软件为同一条read报告了几条比对），要求`NH≤1`；若不存在该标签，则不根据这一项排除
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

##### try2

尝试IsoQuant分析：第一次使用默认参数，会考虑读段polyA尾，但我们在预处理阶段已经主动去除了poly(A)尾。IsoQuant提供了`--polya_trimmed`和`--polya_requirement`参数，分别用于描述输入数据的poly(A)剪切情况和设置转录本报告时的poly(A)要求，因此我们设置了这两个参数进行了第二次尝试，之后我们将这两次IsoQuant结果与bambu进行了比较
- 直接按照软件输出统计：

  | 转录本类型        |       bambu | IsoQuant原版 | IsoQuant polyA版 |
  | ----------------- | ----------: | -----------: | ---------------: |
  | 已有GENCODE转录本 |     222,217 |      119,240 |          100,331 |
  | 新多外显子转录本  |       6,570 |       70,184 |           85,522 |
  | 新单外显子转录本  |         206 |          316 |           72,032 |
  | **新转录本合计**  |   **6,776** |   **70,500** |      **157,554** |
  | **全部转录本**    | **228,993** |  **189,740** |      **257,885** |

  - bambu报告的已有转录本明显更多
  - IsoQuant报告的新转录本明显更多，尤其是polyA版的单外显子转录本
- 具体来看新转录本：先提取bambu完整注释文件中提取了509,650条GENCODE参考转录本，并确认其ID集合与IsoQuant参考计数表完全一致，重新比较每条RNA的外显子结构
  
  剪接链：假设两条转录本分别具有以下外显子
  
  | 转录本 | exon1   | exon2   | exon3   |
  | ------ | ------- | ------- | ------- |
  | RNA1   | 100–200 | 500–600 | 800–900 |
  | RNA2   | 150–200 | 500–600 | 800–950 |

  虽然两条RNA的起点和终点不同，但它们的两个剪接连接完全一致，因此属于同一条剪接链。对于软件报告的新转录本，进一步分为以下几类：
  - 单外显子：没有剪接连接，单独分析
  - 已有剪接链：与某条GENCODE转录本的全部剪接连接完全相同
  - 已有剪接链的连续子集：只包含某条较长GENCODE转录本的一部分连续剪接连接，可能存在截短
  - 已有剪接连接的新组合：每个剪接连接都出现过，但组合方式未出现过，且不属于上述情况
  - 包含新剪接连接：至少一个剪接连接在GENCODE中从未出现过
  
  将最后两种作为新剪接链候选，只有转录起止位置变化的也保留，在分析alternative promoter和alternative 3′时还会用到

  | 软件报告的新模型           |     bambu | IsoQuant原版 | IsoQuant polyA版 |
  | -------------------------- | --------: | -----------: | ---------------: |
  | 单外显子                   |       206 |          316 |           72,032 |
  | 已有剪接链                 |         0 |          197 |           22,505 |
  | 已有剪接链的连续子集       |         0 |        6,143 |            7,852 |
  | 已有剪接连接的新组合       |     2,252 |       15,486 |           14,679 |
  | 包含新剪接连接             |     4,318 |       48,358 |           40,486 |
  | 合计                       |     6,776 |       70,500 |          157,554 |
  | **新剪接链候选，按链去重** | **6,570** |   **63,823** |       **53,689** |

  - 虽然polyA版报告的新转录本比原版多了87,054条，但真正具有新剪接结构的候选反而少了10,134条
  - polyA版增加的主要是单外显子模型，以及与已有转录本剪接链相同、起止位置不同的模型
- 三套方法找到的是不是同一批新转录本

  | 比较范围                | 共有新剪接链 |
  | ----------------------- | -----------: |
  | bambu与IsoQuant原版     |        3,770 |
  | bambu与IsoQuant polyA版 |        3,660 |
  | 两版IsoQuant            |       42,862 |
  | 三套均发现              |        3,113 |
  | 仅bambu发现             |        2,253 |
  | 仅IsoQuant原版发现      |       20,304 |
  | 仅IsoQuant polyA版发现  |       10,280 |
  | 三套取并集              |       76,903 |

  - bambu发现的6,570条新剪接链中，有4,317条能被至少一版IsoQuant找到，占65.7%；还有34.3%仅由bambu发现
  - 两版IsoQuant共同发现了39,749条bambu没有发现的新剪接链
- 这些新增模型是不是因为支持read太少：进一步统计了新剪接链候选对应的模型计数和样本分布
  
  | 指标                        | bambu | IsoQuant原版 | IsoQuant polyA版 |
  | --------------------------- | ----: | -----------: | ---------------: |
  | 模型总计数中位数            |  59.1 |           10 |                8 |
  | 有表达的样本数中位数        |    19 |            7 |                6 |
  | 新剪接链数量                | 6,570 |       63,823 |           53,689 |
  | 总计数≥3且至少2个样本有表达 | 6,427 |       56,734 |           45,950 |
  | 保留比例                    | 97.8% |        88.9% |            85.6% |

  - bambu筛出的新模型通常具有更多的样本支持
  - IsoQuant确实发现了大量表达量相对较低的模型
  - 即便排除仅有极少数计数或单个样本支持的模型，IsoQuant仍然保留了大量额外候选

**重点看我们关心的hERV相关转录本**：与前面bambu一样都使用旧版本的hERV注释
- 所有与hERV或MaLR相关的转录本
  
  | 指标             |      bambu | IsoQuant原版 | IsoQuant polyA版 |
  | ---------------- | ---------: | -----------: | ---------------: |
  | 相关转录本总数   |     24,632 |       27,730 |           45,020 |
  | 已有转录本       |     23,371 |       10,592 |            7,812 |
  | 新多外显子模型   |      1,230 |       17,080 |           15,191 |
  | 新单外显子模型   |         31 |           58 |           22,017 |
  | 涉及主hERV位点   |      7,003 |        7,696 |           19,321 |
  | 涉及MaLR位点     |      6,583 |        7,452 |           21,350 |
  | **涉及位点合计** | **13,586** |   **15,148** |       **40,671** |

- 只看具有新剪接结构的hERV相关转录本

  | 指标                 |     bambu | IsoQuant原版 | IsoQuant polyA版 |
  | -------------------- | --------: | -----------: | ---------------: |
  | 已有剪接连接的新组合 |       234 |        3,102 |            1,863 |
  | 包含新剪接连接       |       996 |       12,732 |            8,108 |
  | **新剪接链合计**     | **1,230** |   **15,834** |        **9,971** |
  | ≥3计数且≥2样本       |     1,197 |       13,400 |            7,723 |
  | 涉及主hERV位点       |       783 |        5,300 |            3,482 |
  | 涉及MaLR位点         |       679 |        5,213 |            3,225 |
  | **涉及位点合计**     | **1,462** |   **10,513** |        **6,707** |

  - IsoQuant原版发现的hERV相关新剪接链约为bambu的12.9倍
  - 一条RNA既包含hERV，又具有新的剪接连接，这个新剪接连接是否与hERV本身有关？
  
    例如，某条RNA的第2个外显子包含LTR，但新发现的剪接发生在第8和第9个外显子之间，那么这个新剪接事件与LTR的关系可能比较有限

    进一步统计了至少一个新剪接连接的外显子侧边界直接落在hERV或MaLR实际片段内的情况：

  | 指标                         |   bambu | IsoQuant原版 | IsoQuant polyA版 |
  | ---------------------------- | ------: | -----------: | ---------------: |
  | hERV相关新剪接链             |   1,230 |       15,834 |            9,971 |
  | **新剪接边界直接位于元件内** | **327** |    **3,505** |        **2,744** |
  | 其中涉及主hERV               |     171 |        1,896 |            1,512 |

  - 一部分尤其值得后续研究，可能包含导师之前提到的hERV作为alternative exon、alternative promoter或alternative 3′的情况

**bambu独有的转录本是否值得保留**：之前已经针对bambu模型进行了BAM核验，可以直接判断一些IsoQuant没有找到的模型是否具有原始read支持（这里以位点＋新剪接链为统计单位，因为同一条RNA可能涉及多个hERV位点）

| bambu候选的支持情况                |      总数 | 原版找到 | polyA版找到 | 两版均找到 | 两版均未找到 |
| ---------------------------------- | --------: | -------: | ----------: | ---------: | -----------: |
| 全部关联                           |     1,774 |    1,089 |       1,045 |        931 |          571 |
| 有read支持完整剪接结构             |     1,698 |    1,068 |       1,033 |        919 |          516 |
| 有read同时支持两端                 |     1,598 |    1,019 |         994 |        882 |          467 |
| **≥3条read支持两端且来自≥2位供体** | **1,159** |  **805** |     **810** |    **712** |      **256** |

- 如果把剪接边界允许的偏差放宽到±3bp，256对中仍有249对无法被两版IsoQuant找到，涉及181条不同的新剪接链
- 而且这里面存在一些read支持非常充分的例子

  | bambu模型   | 相关基因 | 相关元件 | 支持两端的read数 | 供体数 |
  | ----------- | -------- | -------- | ---------------: | -----: |
  | BambuTx2372 | DDRGK1   | MLT1L    |              858 |     30 |
  | BambuTx1390 | HSPA12A  | MLT1H2   |              699 |     29 |
  | BambuTx2220 | ZNF317   | MLT1J    |              428 |     30 |
  | BambuTx2220 | ZNF317   | LTR33B   |              346 |     30 |

  这些模型在之前严格的BAM核验中有大量read支持

两个IsoQuant版本之间的对比：
- 对转录本起止位置的判断：从三套结果中选出407条的新剪接链（三套结果的全部剪接连接完全一致、且均关联到同一个hERV位点，均只有一个转录本模型且在bambu中通过bam核验），比较两版IsoQuant与bambu模型的起止位置差异

  | 指标                   | IsoQuant原版 | IsoQuant polyA版 |
  | ---------------------- | -----------: | ---------------: |
  | 5′端坐标差异中位数     |         51bp |             37bp |
  | **3′端坐标差异中位数** |     **33bp** |          **1bp** |
  | 5′端相差≤50bp          | 203（49.9%） |     249（61.2%） |
  | 3′端相差≤50bp          | 210（51.6%） |     330（81.1%） |
  | 两端均相差≤50bp        | 109（26.8%） |     193（47.4%） |

  又读取了PolyASite 2.0数据库，比较这407条转录本的3′端与最近同链已知polyA位点代表坐标的距离

  | 方法             | 3′端距已知PolyASite≤50bp |
  | ---------------- | -----------------------: |
  | bambu            |             250（61.4%） |
  | IsoQuant原版     |             197（48.4%） |
  | IsoQuant polyA版 |             248（60.9%） |

  说明：**polyA版在3′端位置上的一致性明显提高**
- polyA版新增的22,017条hERV相关单外显子转录本是否可信：独立hERV转录本本身就可能没有剪接，所以不能简单排除单外显子模型，但polyA版新增的数量实在太多了
  - 53.6%的模型完全位于已有基因内含子内，且不涉及任何同链参考外显子：需要考虑未完全剪接的RNA、宿主基因转录产物等可能性
  - 只有1.5%的模型满足单个hERV或MaLR位点覆盖RNA长度≥80%：大量模型只是较长RNA中包含了一小段重复序列
  - 但其中确实有值得研究的独立hERV转录本候选：设置一组比较严格的筛选条件（同一个位点覆盖RNA长度≥80%；RNA的5′端和3′端均位于该位点实际片段内；3′端距离同链PolyASite≤50bp；模型总计数≥3，至少2个样本具有表达），最终筛出19条候选，其中18条与元件同向

    | 位点            | RNA长度 | 元件占RNA比例 | 模型总计数 | 样本数 | 距PolyASite |
    | --------------- | ------: | ------------: | ---------: | -----: | ----------: |
    | HERVL_7p21.3a   | 5,678bp |          100% |         38 |     19 |         3bp |
    | HARLEQUIN_Xq23b | 4,570bp |          100% |         29 |     17 |        18bp |
    | HERVL_3q21.2    | 3,085bp |          100% |          8 |      6 |         2bp |
    | HERVE_12p13.31a | 6,008bp |          100% |          7 |      5 |         0bp |
    | HML4_17q21.31   | 5,760bp |          100% |          4 |      4 |        13bp |

从具体原理而不是结果上来说，哪种方式更适合我们？仅就已经运行完的PacBio数据来说
- 我们交给IsoQuant的read已经经过定向，且它的polyA尾已经被主动剪除
- 有一个容易忽略的问题，我们没有要求所有保留下来的read原本都必须具有polyA尾
- 两版的参数设置区别：
  - `--polya_trimmed`决定如何判断read有没有polyA尾

    | 参数值      | 软件如何处理                                                                   |
    | ----------- | ------------------------------------------------------------------------------ |
    | `none`      | 假定polyA尾未被剪除，直接从read序列中检测                                      |
    | `stranded`  | 对能够根据剪接位点或基因注释确定方向的read，认为其3′端具有polyA尾              |
    | `all`       | 假定所有read均剪除过polyA尾，根据比对方向，将每条read的3′端标记为具有polyA支持 |
    | `list:FILE` | 根据外部提供的read ID列表判断哪些read具有polyA尾                               |
    | `flnc:FILE` | 根据PacBio Iso-Seq refine产生的报告恢复每条read的polyA信息                     |

    - 原版相当于告诉软件：请检查每条read的序列，看看末端有没有polyA尾
    - polyA版相当于告诉软件：所有read的polyA尾都已经被剪掉了，请直接把它们的3′端作为具有polyA支持的位置

    这就解释了实际日志中的巨大差异：原版的0.1%主要反映预处理后的残留polyA信号，polyA版的100%则来自人为指定的假设

    | 指标                |       原版 |    polyA版 |
    | ------------------- | ---------: | ---------: |
    | 总read分配记录      | 94,860,451 | 94,860,451 |
    | 被判断为具有polyA尾 |     91,597 | 94,860,451 |
    | 比例                |      0.10% |       100% |

  - `--polya_requirement`决定构建转录本时是否强制要求polyA证据

    | 参数值   | 含义                                                    |
    | -------- | ------------------------------------------------------- |
    | `auto`   | 当至少70%的read具有polyA时，通常要求转录本具有polyA支持 |
    | `never`  | 通常不强制要求polyA支持                                 |
    | `always` | 要求转录本具有polyA支持                                 |

    但是官方还专门规定了一个例外：新发现的单外显子转录本始终需要polyA支持
- 因此对单外显子转录本来说，两版实际执行的polyA强制要求完全相同，差别在于哪些read被认为具有polyA支持
  
  原版只能利用0.1%的polyA标记记录，polyA版则可以利用全部记录。这才是两版结果差异巨大的主要原因
- 为什么polyA版对转录本3′端的判断更加准确
  - IsoQuant如何构建一个转录本：首先根据长读长比对结果建立内含子图，可以简单理解为：
    - 根据read识别剪接连接
    - 将同一条read中连续出现的剪接连接关联起来
    - 根据read支持数量、已有注释以及邻近剪接结构纠正部分比对错误
    - 确定RNA的起点和终点（用到polyA信息）
    - 从图中提取具有read支持的完整转录本路径
  - 为什么需要polyA信息：假设某条RNA具有完全相同的剪接结构，但不同read的3′端位置如下
  
    | read  | 3′端位置 | 原本是否具有polyA尾 |
    | ----- | -------: | ------------------- |
    | read1 |    1,000 | 是                  |
    | read2 |    1,003 | 是                  |
    | read3 |      998 | 是                  |
    | read4 |    1,005 | 是                  |
    | read5 |    1,250 | 否                  |

    如果软件知道哪些read具有polyA尾，就可以发现大量末端集中在1,000bp附近，并且具有polyA支持，从而将这里作为RNA终点的候选；如果polyA信息全部丢失，软件就只能更多地依赖read比对终点及图中的其他结构来推断。缺失polyA信息可能使部分转录本的末端出现过度延伸

为什么IsoQuant和bambu找到的转录本会有这么大差异：它们判断一个新的RNA结构是否值得收录的方式不同
- IsoQuant依据剪接结构和read支持构建转录本，bambu利用机器学习判断候选结构的可靠性

  | 比较项目           | IsoQuant                       | bambu                        |
  | ------------------ | ------------------------------ | ---------------------------- |
  | 基础结构           | 内含子图                       | 相同剪接模式的read class     |
  | 新转录本判断       | 剪接结构、图结构及read支持条件 | 综合多种特征的机器学习评分   |
  | 控制发现范围       | 模型构建策略及相关阈值         | NDR等参数                    |
  | polyA信息          | 明确参与转录本末端构建和筛选   | 综合利用末端位置、序列等特征 |
  | 多样本处理         | 可合并多份BAM构建模型          | 可综合多个样本的候选评分     |
  | 我们实际使用的设置 | sensitive_pacbio               | NDR auto                     |
  | 本次新剪接链数量   | 53,689或63,823                 | 6,570                        |

- 举一个简单的假设例子：某个高表达基因具有10,000条read，其中有10条read支持一种新的剪接结构
  - IsoQuant在该结构满足剪接及read支持要求的情况下，可能将其报告出来
  - bambu还会考虑这10条read只占整个基因表达量的0.1%、两端是否一致以及其他特征，最终可能给出较低的评分
  - 反过来，某些能够通过bambu综合评分的结构，也可能因为不满足IsoQuant的图构建或过滤规则而被遗漏
- gpt更偏向IsoQuant作为候选转录本发现的主要工具，以bambu作为补充发现和结构交叉核验工具，最终统一回查BAM
  
  理由是我们关注的hERV转录本可能：
  - 表达量较低
  - 仅在部分供体中出现
  - 存在未被GENCODE收录的剪接结构
  - 可能产生单外显子RNA
  - 转录起止位置具有明确的生物学意义
  
  我们希望尽可能发现这些候选，并且后面已经设计了针对hERV的原始read核验流程。因此，候选发现阶段适当提高敏感性是合理的，最终利用统一标准控制收录质量

  同时保留bambu，是因为它使用了不同的结构可靠性判断方法，能够补充部分IsoQuant遗漏的模型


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

![AD_2_1](/upload/md-image/other/AD_2_1.webp){:width="600px" height="600px"}
- 上方是样本数据构成
- 中间左侧：曼哈顿图，表示全基因组关联分析找风险位点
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

**Fig.2 从多祖源GWAS得到风险位点**

![AD_2_2](/upload/md-image/other/AD_2_2.webp){:width="600px" height="600px"}
- 使用刚刚在fig1中介绍的“把五个祖源的GWAS结果做固定效应荟萃分析”，之后从显著SNP划出风险区间：给每个达$$P<5\times10^{-8}$$的SNP向两侧各扩250kb，同染色体上重叠的窗口合并，每个区间用P值最小的SNP代表(lead SNP)
- 圆周按染色体位置排列，每个点是一个SNP，纵轴是$$-\log_{10}P$$，越往外表示关联证据越强
  - 深色点：$$P<5\times10^{-8}$$，达到全基因组显著性
  - 浅色点：$$5\times10^{-8}\le P<5\times10^{-5}$$
- 外圈是各区间里可能起作用的基因（基因名来自后续的效应基因提名），红字对应新位点

![AD_2_s2](/upload/md-image/other/AD_2_s2.webp){:width="600px" height="600px"}
- Extended Data Fig.2将五个祖源各自的GWAS画成五张曼哈顿图

  | 区间在哪个分析中显著  |  区间数 | 其中新位点 |
  | --------------------- | ------: | ---------: |
  | 五祖源合并和EUR均显著 |     105 |         31 |
  | 仅五祖源合并显著      |      13 |         10 |
  | 仅EUR显著             |       9 |          7 |
  | **合计**              | **127** |     **48** |

- 每个面板横轴是染色体位置，虚线是同一显著阈值，纵轴范围随面板变化
  - EUR画到125，APOE峰超出范围
  - EUR有114个位点，AFR有TREM2、SORL1和APOE三个
  - EAS有SORL1和APOE两个
  - AMR和SAS在当前样本下没有过线
- 说明各组的检出能力与样本量、等位基因频率和LD结构有关

**Extended Data Fig.4 + Supplementary Fig.10b**：加入proxy后有什么变化

![AD_2_s4](/upload/md-image/other/AD_2_s4.webp){:width="600px" height="600px"}
- 上半部是病例–对照GWAS，下半部是proxy GWAS，病例–对照检出95个，proxy检出12个；在127个位点中，加入proxy增加32个达标位点，其中24个是新位点

![AD_2_ss10](/upload/md-image/other/AD_2_ss10.jpg){:width="600px" height="600px"}
- 横轴为直接病例–对照效应，纵轴为校正到同一尺度的proxy效应
- a画124个共有lead SNP，b去掉APOE lead SNP后重画
- 说明用父母病史估出来的SNP效应，乘以2校正后，和用本人是否患AD估出来的效应总体相近。比如，同一个SNP在本人病例–对照分析里与AD风险升高有关，在proxy分析里通常也是同方向，效应大小也接近
  - 图a比较了两套分析都有结果的124个代表SNP，拟合斜率是1.069，接近1 
  - 图b去掉效应特别大的`APOE`代表SNP后，斜率仍接近1（1.049），说明其余位点也能看到这种一致性

**怎样从风险位点找到候选基因（Table 1、Fig.1右侧）**
- **效应基因(effector gene)**指作者推测可能在这个区间的遗传风险中起作用的基因
- **作者怎样选效应基因**：先查这个区间里有没有基因已经被已有外显子组研究选出来，再参考用本次GWAS结果算出的候选基因排名
  - 优先看既往的**外显子组关联研究(exome-wide association study, ExWAS)**，找基因的蛋白编码区里有没有与AD有关的罕见变异
  - 其次看**FLAMES**给候选基因排的顺序
    - 同一区间的SNP常一起遗传，作者先做**精细定位(fine-mapping)**，结合各SNP的AD关联和相互间的LD，看哪些SNP最有可能导致AD风险
    - FLAMES是一个给GWAS区间内的候选基因打分的模型，FLAMES结合这些SNP与各基因的距离、是否可能调控基因表达，以及基因的功能特征等信息，判断信号最可能通过哪个基因起作用
  - 前两项证据不足时，已知位点参考既往GWAS提名的基因，新位点结合分子QTL（与基因表达、蛋白量等分子特征有关的遗传位点）的共定位和孟德尔随机化结果，再看离代表SNP最近的基因和已有实验
  - 不同证据指向多个基因、难以选出一个时，作者并列报告这些候选基因
- 以第61号位点为例，代表SNP是rs34221447，FLAMES提名了SYK，作者再用小胶质细胞的表达数据查它和AD的关联
  - **表达定量性状位点(expression quantitative trait locus, eQTL)**是与基因表达量有关的基因组位点，比如某个SNP的不同等位基因对应SYK表达偏高或偏低
  - **共定位(colocalization)**：比较同一区间的GWAS和eQTL，两个峰的位置接近、周围SNP的信号分布也相似时，支持它们来自同一处变异
  - **孟德尔随机化(Mendelian randomization, MR)**：借助遗传变异(SNP)来推断因果关系（基因-疾病）。以基因X为例，作者先从eQTL数据里找一个SNP，携带某个等位基因的人平均有更高的X表达；再去查AD的GWAS，看携带同一个等位基因的人，AD风险是升高还是降低。这个SNP就是用来推断表达效应的工具变量，如果这个SNP对AD的影响是通过改变X的表达产生的，就支持X表达升高（提高X表达的等位基因）可能增加AD风险
  - 小胶质细胞里的SYK eQTL和AD关联有证据指向同一个变异，MR提示遗传预测的SYK表达偏低与较高的AD风险有关
- Fig.1右侧的药丸表示潜在的药物靶点，作者用**药物–基因数据库(DGIdb)**查哪些已有药物会作用于候选基因或其产物，新位点的候选基因中有17个查到了与已批准药物的相互作用
- Fig.1右下是**多效性线索(pleiotropic findings)**，作者把AD风险区间和其他疾病或脑病理的结果对照，找到重叠的区间后，再用共定位看两种关联是否可能来自同一个变异
  - 例如UBE2V1–SPATA2区间，共定位支持AD与肌萎缩侧索硬化(ALS)可能共享同一变异，模型给出的共享概率约95%，这段区域也曾在额颞叶痴呆(FTD)研究中报道

**遗传信号集中在哪些功能（Fig.1左下）**
- 先做**基因层面的关联分析(gene-based association analysis)**：把GWAS里每个SNP各自的关联结果，整理成每个基因一个关联结果。比如，基因X所在的基因组区间里有3个SNP，GWAS已经分别算出这3个SNP与AD关联的P值。MAGMA把这3个SNP的关联证据合起来，同时考虑它们LD的情况，最后为基因X算出一个P值。这个基因层面的P值越小，说明基因X这个区域里的遗传变异与AD有关的证据越强
  - MAGMA是一个做GWAS下游分析的统计软件，GWAS给出的是“每个SNP与AD的关联结果”，MAGMA先把这些结果汇总成每个基因的AD关联分数，再用这套分数检验哪些通路或细胞类型的基因更集中地携带AD遗传信号
- 再用MAGMA做**基因集富集分析(gene-set enrichment analysis)**，看同一组基因对AD的影响是否强于背景基因，最后有72组达到显著标准
  - 作者用**两两条件分析(pairwise conditional analysis)**把两份名单一起检验，如果考虑另一组后，一组的证据明显变弱，两组可能反映的是同一批遗传信号，作者把相近的结果归到一起
- 几个例子
  - **免疫激活**：细胞激活集合中有PLCG2、PTK2B、CR1等带关联信号的基因。PLCG2介导受体下游信号，也涉及小胶质细胞功能，因此一个免疫集合可以包含多种免疫细胞共享的基因
  - **淀粉样蛋白分解代谢**：SORL1参与APP的内体分选，APH1B、PSEN1、PSEN2涉及γ分泌酶，PICALM参与囊泡运输
    - APP：淀粉样前体蛋白，APP被切割后可产生Aβ蛋白
  - **脂质结合**，富集集合包括磷脂、磷脂酰胆碱和磷脂酰肌醇（都是细胞膜的重要成分）结合，可联系到APOE介导的脂质运输以及PICALM相关的小胶质脂滴和吞噬功能

**Fig.3 AD中哪些细胞的表达变化富集遗传信号**

**和AD遗传关联较强的基因，平时在哪类脑细胞里更活跃(Supplementary Fig.7)**

![AD_2_ss7](/upload/md-image/other/AD_2_ss7.jpg){:width="500px" height="500px"}
- 7a做细胞类型富集分析(cell-type enrichment analysis)：拿两份数据，一份是MAGMA算出的每个基因和AD的遗传关联强弱，另一份是正常人的各类脑细胞的基因表达量
  - 先用每个基因在各类细胞里的平均表达量作参照，再问“在某一类细胞里相对高表达的基因，是否也与AD关联更强”
  
    比如基因A和B在小胶质细胞里的表达量都是10，但A在其他细胞里大多只有2，B在其他细胞里也差不多是10。这样看，A的表达更偏向小胶质细胞。作者发现，像A这样偏在小胶质细胞里表达的基因，整体上与AD的遗传关联也更强，海马、前额叶等多套数据都指向这个结果
  - 横条对应不同数据中的细胞类型，越长表示富集证据越强，海马、前额叶等多套数据都指向小胶质细胞（脑内的一类免疫细胞）
  - 作者保留30个在几套数据里都偏在小胶质细胞表达、同时又有较强AD遗传关联的基因
- 7b：小胶质细胞处于哪种状态时，代表基因更集中地带有AD遗传信号？
  - 用MAGMA分别检验[Sun等](https://doi.org/10.1016/j.cell.2023.08.037)给出的12组代表基因，看看稳态（维持日常功能）、炎症等状态的基因是否富集AD遗传信号
  - 炎症II型排在前面，虚线是同时比较12组时用的显著标准，12组都没过线（Bonferroni校正后p值0.05）

**AD中哪些细胞的表达变化与AD遗传关联有关(Fig.3)**：Supplementary Fig.7比较非AD样本中细胞类型特异基因，Fig.3比较AD与对照的差异表达基因

![AD_2_3](/upload/md-image/other/AD_2_3.webp){:width="500px" height="500px"}
- **先看病例和对照的表达差异**
  - 表达数据来自[Nakatsuka等](https://doi.org/10.1038/s41467-025-62579-z)汇总的前额叶snRNA-seq，他们先用pseudobulk的方法先把同一个样本、同类细胞核测得的表达量加和，再按样本比较病例和对照
  - 在每种细胞类型内部差异表达分析，找出在AD中表达升高或降低的基因
  - SumRank找在不同数据集里重复出现同方向变化的基因（也是在每种细胞类型内）
- **用MAGMA做基因属性分析(gene property analysis)**，把同一个基因的GWAS和差异表达结果综合，看上调的统计证据（p值）越强的基因，AD遗传关联是否也越强，再用同样的方法看下调；如果越上调的基因的AD遗传关联也越强，就称为“AD中上调程序富集”
- fig3：画每种细胞P值更小的方向
  - 横轴是21类细胞或亚类，蓝色为胶质，绿色为内皮，浅紫为神经元
  - 纵轴是$$-\log_{10}P_{\rm MAGMA}$$乘方向
  - 柱子向上表示AD病例中的上调程序富集，向下表示下调程序富集，柱长表示富集显著性
  - 虚线是Bonferroni校正后p值0.05
  - 小胶质细胞的上调基因富集过线，Sncg（γ-突触核蛋白）、Sst（生长抑素）两类抑制性神经元和L6 IT Car3（皮层第6层的一类兴奋性神经元）的下调也过线
- **再做条件分析(conditional analysis)**，看这些富集信号是否依赖各类细胞共有的变化
  - 比如有些和AD关联强基因在很多类神经元里都下调，几个亚类的富集就可能来自同一批基因
  - 作者把每个基因在各类细胞中上调或下调的平均证据作为参照，再看考虑这些共有变化以后，某一类细胞自己的变化是否仍与AD遗传关联有关
  - 小胶质细胞上调的富集仍过线，三个神经元亚类只达到未校正p值0.05，可能反映了多类神经元共有的下调

**怎样从这些信号找到具体基因(Supplementary Note 12 + Supplementary Data 9、16)**：作者根据前面得到的差异表达p值和gwas的校正后p值\<0.05，从小胶质细胞里挑出31个在AD中有上调证据、同时与AD有较强遗传关联的基因（其中12个也在Supplementary Fig.7挑出的30个基因里）；神经元则要求在三个亚类中下调p值\<0.05，同时gwas的校正后p值\<0.05，取交集得到三个基因
- **APH1B**：通过神经元的筛选。APH1B编码的蛋白是γ分泌酶的一部分，这组蛋白参与切割APP，提供了神经元表达变化可能与APP加工有关的线索

**Fig.4 常见SNP的遗传力有多大，能否预测AD风险**

![AD_2_4](/upload/md-image/other/AD_2_4.webp){:width="500px" height="500px"}
- fig4a：
  - **责任度(liability)**：一个人有多容易患病的连续数值。作者假定人群患病率是5%，相当于把责任度最高的5%预测为患病。用于把“是否AD”的指标换成“AD风险”指标，也就是把遗传力表示为“SNP能解释多少人与人之间的患病倾向差异”
  - LDSC和SBayesRC都是看SNP的遗传力占比
    - **LDSC**：连锁不平衡评分回归。和周围变异联系更多的SNP，在GWAS里是不是平均显示出更强的AD关联？这些SNP更容易间接发现附近风险变异的信号。具体来说，画一张图，每个点是一个SNP，横轴是它的LD分数，纵轴是它在GWAS中与疾病的关联强度，看关联强度随LD分数升高了多少（斜率），用它估算这些SNP合起来能解释多少SNP遗传力
    - **SBayesRC**：把很多SNP放在一起估计各自的影响，同时考虑哪些SNP常一起遗传，减少把同一个遗传信号算两遍的情况，也参考变异所在位置的功能信息（比如某个SNP落在可能调节基因表达的区域）
  - 横轴是祖源，纵轴表示人与人的患病倾向差异中，有多少能由SNP解释
  - 用同一批欧洲祖源病例–对照数据，LDSC估到约6%，SBayesRC约16%，LDSC大幅低估了AD的SNP遗传力；东亚和非洲祖源的估计区间更宽，祖源之间的比较还有较大不确定性
- fig4b：
  - **多基因评分(polygenic score, PGS)**：用SBayesRC根据GWAS给每种变异估一个权重，按一个人携带哪些变异、各有几份，把对应的分值加起来；`EUR`模型只用欧洲祖源权重，`Multi`模型就是综合EUR、AFR、EAS三个祖源，用留一队列验证的方法估算权重
    - **留一队列验证(leave-one-cohort-out validation)**：每轮构建PGS时，都把待评估队列从训练GWAS里排除。例如要在UK Biobank里验证，就先从用来估计SNP权重的GWAS里排除整个UK Biobank，再用其他队列算出的权重给这批人打分
- **Fig.4b怎样比较评分的效果**
  - 先用前10个**遗传主成分(principal components, PCs)**概括每个人的遗传背景，建立基线模型；再保留这10个PC、加上PGS，算两个模型的解释度
  - 横轴每一列是一批测试样本（左边是临床队列，右边是生物样本库），纵轴的增量R<sup>2</sup>表示多解释了多少患病倾向差异
  - 蓝点是用欧洲祖源GWAS构建的PGS，浅色点是用多祖源GWAS信息构建的PGS
  - PGS能额外提供AD预测信息：加上PGS后，两个欧洲祖源的临床队列多解释了约14.5到16.9个百分点（DemGene约16.9个百分点），两个欧洲生物样本库约10个百分点
  - 多祖源PGS和欧洲祖源PGS在大多数测试样本中表现接近，而且预测表现因测试样本而异：用多祖源PGS时，两个欧洲祖源临床队列的增量约为14.5%–16.9%，高于两个欧洲祖源生物样本库的约10%。在本研究的非洲和东亚祖源测试样本中，两种评分的增量都低于四批欧洲祖源样本

**作者对APOE的单独处理**：
- **估遗传力(Fig.4a, Supplementary Data 18)**，rs429358标记APOE-ε4，这个位点与AD关联很强，常跟它一起遗传的SNP也可能在GWAS里显示关联
  - 作者先模拟一批病例和对照，设定这些SNP合起来能解释12%的患病倾向差异。用SBayesR把所有SNP一起估得14.3%，单列rs429358并去掉同一连锁区段的其他SNP后估得12.2%（均为5次平均），后者更接近设定值
  - 分析真实数据时，作者沿用这套处理，在同一个SBayesRC模型里把rs429358单列为固定效应(fixed effect)，去掉同一连锁区段内的其他SNP，区段外的SNP仍一起估，最后分别算这两部分的遗传力贡献
  - 欧洲祖源的总SNP遗传力约16%，rs429358一个位点就贡献约6个百分点，占总SNP遗传力的近四成
- **做预测(Extended Data Figs.6–7)**，邻近的SNP也可能带着APOE信号，所以作者以rs429358为中心，去掉两侧各5Mb内的全部SNP，再按每人带了哪些区域外变异、每种带几份，把对应的分值加起来，得到区域外PGS

  ![AD_2_ss6](/upload/md-image/other/AD_2_ss6.webp){:width="500px" height="500px"}
  - 在同一队列里，分别数每个人有几份ε2和几份ε4，把这两个数和前10个遗传主成分一起放进预测模型，再加上区域外PGS重算解释度，结果多解释了一部分患病倾向差异
  - 知道每个人带几份ε2和ε4之后，区域外的SNP还能提供额外的预测信息

#### Four distinct trajectories of tau deposition identified in Alzheimer’s disease

[原文链接](https://www.nature.com/articles/s41591-021-01309-6)

阿尔茨海默病中的tau沉积，能否用一条共同的路线描述，还是需要几条不同的路线？
- AD有两类标志性病理：一类是Aβ斑块，这里主要用Aβ阳性帮助确认有认知症状的受试者具备AD相关病理证据；另一类是异常tau蛋白聚集，它是本文研究的对象
  - Tau PET通过注入能与聚集tau结合的放射性示踪剂，再扫描示踪剂在脑内的分布，得到各脑区tau累积的间接读数
  - 示踪剂也可能在其他组织上产生信号，这叫非靶结合
- 此前常用的Braak分期来自尸检染色：经典顺序大致是内嗅皮层附近先出现tau病理，随后扩展到内侧颞叶和其他皮层。作者发现，以往研究已经描述过一些系统偏离这一顺序的人，例如外部皮层tau较多、内侧颞叶相对保留的人
- 本文要判断的是，tau PET信号在不同人脑里的分布差异（有的人在内侧颞叶信号更明显，有的人在顶叶的楔前叶信号更明显）能不能归纳成几种常见的进展顺序，并在另一批受试者中找到相似的模式
- 区分两个量：
  - 亚型：描述哪些脑区先出现较强的tau信号、哪些脑区到了较晚阶段才出现
  - 分期：描述某个人已经走到自己那条轨迹的哪一步

| 数据                 | 纳入人数与测量                                                                                                 | 在本文中的用途                     |
| -------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------- |
| 发现队列             | 5个队列共1,143人，使用flortaucipir做tau PET。707人认知正常，223人为Aβ阳性的轻度认知障碍，213人为Aβ阳性的AD痴呆 | 学习tau轨迹，比较亚型的临床特征    |
| 独立验证队列         | BioFINDER 2，正文报告469人，使用RO948做tau PET                                                                 | 在换人群、换示踪剂的条件下重新拟合 |
| 发现队列中的随访数据 | 735人有重复MMSE评分，519人有重复tau PET                                                                        | 分别研究认知下降速度和tau影像变化  |

**Extended Data Fig.1：每人只做一次tau PET，怎样推断哪些脑区先受累？**

![AD_3_s1](/upload/md-image/other/AD_3_s1.webp){:width="600px" height="600px"}

- Extended Data Fig.1b：怎样把一张扫描图变成各脑区的tau分数？
  - PET和MRI各提供什么信息：做tau PET(正电子发射断层成像)时先注射放射性示踪剂，再用PET测量示踪剂在脑内的分布。示踪剂在聚集tau较多的部位往往更富集。结构MRI(磁共振成像)能看清脑的解剖结构。作者先校正PET扫描时头动引起的错位，再把PET和同一个人的MRI对齐，这一步叫配准。按解剖图谱划出ROI(region of interest，感兴趣区)，就能在对齐后的PET上计算每个ROI的平均信号
  - 这四幅小图都是左侧颞叶的直方图。每个人在每幅图里贡献一个值，纵轴始终是落在横轴各数值区间的受试者人数。例如左上的柱子越高，表示有越多人的左侧颞叶SUVR落在那个区间
  - 左上：原始的相对摄取强度是多少？
    - 横轴是**SUVR（标准摄取值比）**，即该脑区的平均PET信号除以同一个人小脑下部灰质的平均PET信号。比如左侧颞叶为140、参考区为100，SUVR就是1.4。用同一次扫描的参考区作分母，可以抵消整张图共同的比例变化
  - 左下：校正脉络丛信号后，还剩多少？
    - 横轴是图上写的`z SUVR adj. CP`，即校正脉络丛信号后的标准化残差
      
      **CP（choroid plexus，脉络丛）**是脑室内的组织，示踪剂也可能在这里产生非靶信号。作者根据所有人的数据，拟合脉络丛读数与左侧颞叶SUVR的关系。把某人的脉络丛读数代入拟合关系得到一个估计值，再用实测值减去估计值，差值就是残差。左下画的是经标准化的残差，负值表示实测值低于回归模型的估计
    - 怎样估计本区的背景信号？ 用双成分高斯混合模型，让两条可以重叠的钟形分布共同拟合这批人的校正读数。低信号成分用来估计本区的背景水平和波动，图中用灰色表示背景部分，用红色表示异常偏高的部分
  - 右下：比这个脑区自己的背景高多少？ 横轴是`Tau-Z`。用左下灰色背景成分的均值和标准差，把每个人的校正读数换算成$$Z=(x-\mu)/\sigma$$。$$x$$是这个人的校正读数，$$\mu$$是该脑区背景成分的均值，$$\sigma$$是该成分的标准差，表示背景信号的波动大小。Z=0表示与背景均值相同，Z=2表示高出两个背景标准差。各脑区都用自己的背景做参照，因此可以用同一尺度描述异常程度
  - 右上：Z=2、5、10在原始SUVR图中大致落在哪里？ 横轴和左上一样是SUVR，作者把右下三个橙色标记叠到原始分布上，左侧颞叶的示例中约落在1.3、1.5和1.9。作者对10个脑区各自转换，得到每人10个Tau-Z，再把Z=2、5、10作为1a中各脑区的严重程度标记
- 1a：SuStaIn怎样从每人一次的PET中学出tau累积路线？
  - **输入是什么？** 发现队列的1,143人各提供一次用于拟合的基线扫描。经过1b的处理，每人有10个Tau-Z读数，分别来自左右半球的内侧颞叶(MTL)、其余颞叶、顶叶、枕叶和额叶。模型利用的是各区的整组读数，包括仍低于Z=2的读数
  - **怎样写出一条候选路线？** 每个脑区预设Z=2、5、10三个标记，共30个“某区到达某Z值”的事件。每条路线给同样30个事件排顺序。同一区固定按2→5→10排列，模型需要学习不同区的事件怎样穿插。个人只提供扫描当时的10个数，比如顶叶Z=1.6，三个顶叶标记都仍在候选路线里，而1.6为这个人接近顶叶到2以前的阶段提供线索
  - **一条路线如何给一张扫描打分？** 只用内侧颞叶和顶叶举例，保留Z=2和5两个标记。假设甲路线是“内侧颞叶到2→顶叶到2→内侧颞叶到5→顶叶到5”。到第2个事件的位置时，顶叶等于2，内侧颞叶正好在2和5中间，按直线算出3.5。这就是分段线性近似。它让模型能算出沿途每个位置的各区预期值。若某人实测内侧颞叶3.6、顶叶1.6，这组数就与甲路线第2个事件附近的预期值较接近。另一条顶叶走在前面的路线，如果等内侧颞叶达到3.5时顶叶已经达到5，就较难解释顶叶实测只有1.6
    - 正式打分时，模型允许实测值在预期值周围波动。对同一位置，先算每个脑区出现该实测读数的可能程度，再乘起来得到这组读数的似然。把一条路线上不同位置的可能性汇总，就能给这条路线解释该扫描的程度打分。当多条路线都能解释同一张扫描时，这个人的归型概率就会分散
  - **路线顺序是怎么学出来的？** 先从一个满足区内先后约束的初始顺序出发，给所有人的扫描打分，把个人的对数似然相加。然后一次抽出一个事件，试插到所有允许的位置，每次重算全组分数，保留让分数最高的位置。例如把“顶叶到2”往后放，看看是否能更好解释许多“内侧颞叶已高、顶叶仍低”的扫描。轮流调整各事件，直到分数稳定，再用不同的初始顺序重复搜索
  - **怎样从一条路线学到多条？** 如果同时有一批人的扫描显示“顶叶已高、内侧颞叶仍低”，同一条逐步升高的路线很难兼顾两组。拟合下一种类别数时，SuStaIn从已找到的型中尝试拆出两条路线，再用全体扫描重新调整各条路线的顺序和占比。每轮让各人的扫描按匹配程度支持不同路线，同时更新路线，使全组的拟合变好。如此得到1型、2型，直到7型的候选方案
- 1c–f：怎样从1–7条候选方案中选四条，并给人分型？
  - **先用没参加拟合的人检验。** 对每个类别数做十折交叉验证。把参与者分成10份，每轮用9份重新学路线，固定这些路线后给剩下1份的扫描打分，轮换10次。c–e的横轴是分裂次数，从1型开始分裂3次对应4型
  - **c和d看路线能否解释新扫描。** c的留出样本对数似然越高越好，d的交叉验证信息准则(CVIC)越低越好。增加到4型后，c的改善已经很小，d也逐渐变平
  - **e和f看继续细分的结果。** e取每个人最高的亚型概率，超过4型后中位数降到约0.5以下，说明很多人的归类变得模糊。f把相邻类别数方案中有共同成员的型连起来，线越粗表示共同成员越多。虚线框以下的新增型大多由已有的一型继续拆出。作者综合拟合和归类把握，选择4型
  - **选定四条以后，个人怎么归型、分期？** 作者用完整发现队列重新拟合四条路线，并用MCMC在拟合结果附近抽样，估计不同事件排序带来的不确定性。对一个人，先汇总每条路线在各个阶段的匹配程度，找整体最匹配的路线，再在这条路线内找最可能的位置。阶段0对应接近路线起点的扫描。阶段表示模型推断的相对进展，实际走了多长时间需要随访
  - **图里的四型怎样认？** 按1f虚线框内背景圆圈从左到右，依次是蓝色S1边缘系统型、粉紫色S4外侧颞叶型、绿色S2内侧颞叶相对保留型、橙色S3后部型。作者根据各条路线较早或较突出的受累部位命名，接下来的Fig.1比较四型的实测PET分布

**Fig.1：四条tau沉积路线分别从哪些部位开始变得明显？**

![AD_3_1](/upload/md-image/other/AD_3_1.webp){:width="800px" height="800px"}

- 1a：把有明确tau异常的人平均，会看到什么图案？
  - 最终1,143人中有700人归为tau阴性组S0，443人进入S1–S4。作者曾复核初分到S2的54人：这些人皮层信号轻度、散在升高，左右内嗅皮层和左右楔前叶四处的tau阳性概率均低于0.9，认知和Aβ阳性比例也更接近原S0，最后改归S0
  - 在更细的解剖图谱上逐区计算443人的平均tau Z分数，再涂回脑表面。38.8%是这443人占整个发现队列的比例。S0描述的是影像状态，其中也有临床诊断为轻度认知障碍或AD痴呆的人
- 1b：每个人都很容易分到其中一型吗？每个点是一人，四个角代表四型，点越靠近某个角，属于该型的概率越高。虚线框内约占12%，这些人对任何一型的归属概率都不到0.5，大多处于早期，此时能帮助区分路线的异常脑区还很少
- 1c：将443人按亚型分开后，各型的平均tau信号集中在哪里？沿用1a的方法，在四型内部各画一张平均Z分数图
- 1d：考虑到各组疾病严重程度可能不同，哪些脑区在本型仍特别突出？逐脑区做线性回归，以该区tau Z分数为结果，比较一型与其余三型，同时校正SuStaIn分期。对多个脑区的检验做FDR校正，控制判为显著的结果中预期的假发现比例。暖色表示该区在本型更高，冷色表示更低，色标是组间比较的t统计量。因此一个区在1c中很亮，如果其他型也都很亮，在1d中就未必突出
- 1e：同一型内，早期和晚期分别有哪些部位受累？每行是一型，沿行从左向右看。第6期这一列取第2–6期受试者的实测扫描平均，第11期取第7–11期，后面依此类推。这里用处于不同阶段的人拼出变化顺序，只画左半球，左右差异结合1c、d看

| 亚型                              | 人数（占443人） | 结合1c–e看沉积顺序                                                                            |
| --------------------------------- | --------------: | --------------------------------------------------------------------------------------------- |
| S1边缘系统型(limbic)              |    145（32.7%） | 内侧颞叶较早、较突出，包括内嗅皮层和海马附近，随后累及更广泛的皮层。四型中最接近经典Braak顺序 |
| S2内侧颞叶相对保留型(MTL-sparing) |     79（17.8%） | 较早出现信号的是顶叶内侧的楔前叶，随后颞顶和额叶皮层的信号增加，内侧颞叶相对较轻              |
| S3后部型(posterior)               |    135（30.5%） | 枕叶及枕颞交界突出，随分期升高逐渐向前扩展。与S2相比，重点看更靠后的枕叶                      |
| S4外侧颞叶型(lateral temporal)    |     84（19.0%） | 发现队列中较早出现左侧颞叶信号，左右不对称，随后扩展到顶叶和额叶                              |

**Fig.2：换一批人、换一种示踪剂，还能学出相似的四型吗？**

![AD_3_2](/upload/md-image/other/AD_3_2.webp){:width="800px" height="800px"}

- 2a：两队列中，每一型特别突出的脑区是否一致？在BioFINDER 2中沿用四型，使用RO948扫描得到的数据**重新学习事件顺序**。再像1d一样，在各自队列内比较本型与其余三型。每型左边是发现队列，右边是验证队列。S1的内侧颞叶、S2的顶叶和S3的枕颞后部均能对应。S4两次都以一侧颞叶更突出，但发现队列偏左，验证队列偏右
- 2b：怎样量化两张脑图像不像？每一型的平均脑图都能写成一串数，每个脑区一个平均SUVR。行是发现队列的亚型，列是验证队列的亚型，每格是两串数逐区配对后的**空间相关系数r**。两张图在相同位置偏高、相同位置偏低，相关就高。对角线上S1–S4分别为0.78、0.80、0.86、0.70，其中S3最相似。S4可以概括为容易明显侧化的外侧颞叶型，具体哪一侧更突出会随样本变化

**Table 1：总体认知水平相近时，四型各自更容易损害哪项能力？**

各队列使用的认知测验不同。作者先在队列内把测验成绩标准化，再把测量同一领域的成绩取平均，得到记忆、执行功能、语言和视空间四项分数。四项再平均，得到总体认知综合分。比较各型的**相对认知分数**时，先用总体认知预测一个领域的成绩，再看实际成绩高于还是低于预期。比较一型与其余三型时，还考虑年龄、性别、教育、队列、临床诊断和SuStaIn分期

| 亚型 | 临床、遗传特征与影像怎样对应？                                                                                              |
| ---- | --------------------------------------------------------------------------------------------------------------------------- |
| S1   | 相比其余阳性亚型，全皮层tau较低、总体认知较好，但记忆是相对弱项，与内侧颞叶受累相符。约75%携带AD风险等位基因APOE ε4         |
| S2   | 较年轻，执行功能相对较弱，包括组织步骤、转换任务和维持目标的能力。约47%携带APOE ε4，低于其他阳性亚型合并后的比例            |
| S3   | 与S0相比，视空间成绩较差，与枕叶参与视觉加工相符。将S3与其余三个阳性亚型比较时，四个认知领域均未见显著的特异差异            |
| S4   | 全皮层tau较高，左右不对称突出，语言是相对弱项。相对记忆较好，但绝对记忆分数仍低于S0，即记忆相对于本组总体受损程度保留得较好 |

**Fig.3：基线影像推断出的亚型和分期，能否对应真实的认知下降和tau变化？**

![AD_3_3](/upload/md-image/other/AD_3_3.webp){:width="800px" height="800px"}

- 3a：影像分期高的人，认知表现也更差吗？每个点是一人，横轴是SuStaIn分期，纵轴是简易精神状态检查(MMSE)分数，满分30分，越高表示整体认知越好。四型内部的拟合线均向下，说明更晚的影像阶段对应更差的认知。MMSE未参与前面的分型
- 3b：较晚阶段的人在扫描时多大年龄？横轴仍是分期，纵轴换为年龄。分期高的人总体较年轻，S1的联系较弱。a、b都在比较不同受试者的基线状态
- 3c：从同一个人前后几次的MMSE看，哪型认知下降更快？
  - 735人有至少两次MMSE，平均随访约1.7年。采用**线性混合效应模型**，允许每个人有自己的起始分数和下降速度，再估计各亚型的平均速度。关注“随访时间×亚型”的交互项，即多过一年，各型平均下降的分数相差多少
  - 模型考虑了年龄、性别、教育、队列、临床诊断和基线分期。横轴是距基线的年数，纵轴是预测MMSE。橙色S3的线较平，粉色S4较陡，S3的整体认知平均下降较慢，S4较快
- 3d：临床诊断相同的人也有差别吗？把个人预测斜率按认知正常(CN)、轻度认知障碍(MCI)、AD痴呆分开画，纵轴越负表示平均每年降得越多。在CN和MCI中，S3的下降均慢于其余三型；在AD痴呆组，S4快于S1和S3
- 3e：这个结果是否主要来自某一个队列？按图内标题，左侧比较S3与其余型，右侧比较S4与其余型。每个队列分别比较斜率，横轴是带方向的t统计量，0表示无差异。Meta是先在各队列估计再加权汇总，Mega是合并个体数据再分析。各队列估计有波动，汇总结果支持S3下降较慢、S4较快
- 3f：同一个人再做一次PET，还会分到原来那一型吗？
  - 519人有重复PET，平均间隔约1.42年。固定基线学到的模型，给两次扫描分别归型。每行是第一次的归型，每列是第二次的归型，格内填人数，例如S1行、S1列的60表示60人两次都分到S1
  - 按图中计数，两次同型或从S0进入阳性亚型的人占88.5%。只看两次均为阳性的人，83.9%保持原型。前者把从尚未出现明确异常到出现异常也算作符合预期的进展
- 3g：哪些人的归型更稳定？按第二次扫描是否保持同型分组，比较第一次扫描的归类概率。稳定组平均为0.91，换型组为0.74。第一次扫描的脑区分布越符合一条典型路线，复查时越容易保持同型
- 3h：保持同型的人每年向前走几步？在持续归为同一阳性亚型的153人中，用末次与基线的分期之差除以间隔年数。总体平均每年前进0.8期，S1–S4依次约为0.78、0.45、0.64、1.73期，S4快于S2和S3。有些人的随访分期低于基线。将相邻阶段的估计不确定性计入后，判为分期下降者由18.6%减至11.1%
- 3i：除了估计往前走几步，还能预测一个人接下来哪些脑区增加得多吗？
  - 先用**Lasso回归**根据年龄、基线分期、亚型等信息预测每年的分期变化。Lasso会压低贡献较小变量的权重。用十折交叉验证，使每个人的速度都由未用此人训练的模型预测
  - 基线分期加上“预测速度×随访年数”，得到预期随访分期。再查各条路线在相应阶段预期的10区tau水平，并按这个人属于各型、各期的概率加权，得到基线和随访两组预测值
  - 对每个脑区用随访值减去基线值，分别得到10个预测变化和10个实测变化。每个点是一人，纵轴是这两串数在该人脑内的空间相关。四型的平均相关均高于0，说明模型能捕捉一部分“哪里增加较多”的信息；也有人接近0或为负，个人预测效果差别较大

**Fig.4：如果tau沿脑区之间的连接扩散，从哪里开始模拟最接近各型的实测分布？**

![AD_3_4](/upload/md-image/other/AD_3_4.webp){:width="800px" height="800px"}

- **网络传播模型(ESM)**：用60名健康年轻人的弥散影像估计脑区之间的神经纤维连接，取平均得到一张结构连接网络。脑区是节点，两区之间的边表示连接强度。选定一个脑区作为种子，让模拟信号沿连接向外扩散，再与实测PET比较
- 4a：如果四型都选择内嗅皮层作为种子，能重现哪型？每行是一型，每个点是一个脑区。横轴是模拟的平均tau阳性概率，纵轴是PET估计的平均阳性概率，即该区信号属于异常成分的概率在组内的平均。空间相关系数的平方$$r^2$$越高，表示模拟和实测的高低信号越集中在相同部位。内嗅皮层能较好重现S1，对S2拟合很弱
- 4b：如果让各型自己选择种子，拟合能改善多少？作者轮换33对左右对应的候选脑区，分别计算个人模拟图和实测图之间的距离，选择平均距离最小的位置，再用组平均脑图的空间$$r^2$$展示效果

| 亚型 | 4a固定内嗅皮层的$$r^2$$ | 4b拟合最好的种子           | 4b的$$r^2$$ |
| ---- | ----------------------: | -------------------------- | ----------: |
| S1   |                   0.704 | 内嗅皮层                   |       0.704 |
| S2   |                   0.038 | 颞中回                     |       0.266 |
| S3   |                   0.413 | 梭状回，位于枕颞交界的腹侧 |       0.592 |
| S4   |                   0.369 | 颞下回                     |       0.503 |

- 4c：如果换一批人，最佳种子还会落在同一位置吗？在每型内部有放回地抽取与原组等量的受试者，重复1,000次，每次重新找最佳种子。颜色表示该脑区在重抽样中被选中的频率
- 4d：在早期和晚期，最能解释个人tau分布的种子一样吗？先给每个人找最佳种子，再按分期分组。每根柱代表一个分期区间，各颜色的高度表示有多少人的最佳种子位于相应脑叶。S1、S3、S4在最早阶段常选中内侧颞叶，S2在最早阶段更多选中顶叶。S2在4b选中颞中回，是把各阶段放在一起寻找一个最能解释整组分布的位置。作者据此推测，随着疾病进展，某些区域可能成为后续累积的次级种子
- 4e：模拟图是通过哪些连接形成的？从左到右依次是实测tau阳性概率、最佳种子与各区的连接强度(Cx)、模型预测的tau阳性概率。先比较左右两张，观察模拟能重现哪些高信号区，再看中图里这些区域与种子的连接。不同亚型用不同种子能改善拟合，提示特定脑区及其连接可能参与累积。S2更换种子后拟合仍最弱，这张平均网络只能解释其部分空间差异

**Fig.5：怎样把四条路线和疾病严重程度放在一起理解？**

![AD_3_5](/upload/md-image/other/AD_3_5.webp){:width="500px" height="500px"}

- 纵向表示病理严重程度，底部四个方向对应四条空间路线。顶部靠拢表示早期信号较弱，各型较难区分；随着病理加重，各型主要累及的脑区和较弱的认知领域逐渐显现。粗体文字表示与其余阳性亚型比较较稳健的差异，普通文字还包括与S0比较得到的特征
- 右侧箭头是作者概括的发病年龄与严重度的关系。前面3b直接测量的是扫描时年龄，3h则用同一个人的重复扫描估计进展速度

**总结**

- 在443名有明确异常tau模式的人中，约三分之一沿最接近Braak分期的边缘系统路线进展；另外三种常见路线分别突出顶叶且内侧颞叶相对保留、突出枕颞后部、突出一侧外侧颞叶
- **核心流程**：每个人的PET与结构MRI对齐→提取左右共10区的信号并换算为脑区Z分数→把各区达到2、5、10设为30个事件→SuStaIn联合学习几种事件顺序以及每个人在各条路线上的位置→用留出样本选择四型。独立队列检验能否重新学到相似图案，重复PET检验同一个人能否沿原路线推进，重复MMSE检验影像亚型能否区分认知预后
- S3的MMSE平均下降较慢，S4较快。网络模型进一步提出一种解释：不同脑区及其连接可能分别参与不同亚型的后续累积。模型种子是根据已有空间分布反推出的候选位置，确定个体最早发生病理的位置还需要更早期的连续观察
