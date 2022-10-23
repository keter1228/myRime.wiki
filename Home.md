安装完成后，将程序文件夹中`data/symbols.yaml`文件，复制到用户文件夹目录下，重命名为`mysymbols.yaml`。

# 文件说明
"default.yaml"用来调试全局方案，切换其他输入方案后，定制内容依旧有效。

"luna_pinyin.schema.yaml"用来调试单个输入方案，制定成功后只对改方案有效，五笔、双拼用户，找到对应的“方案名.schma.yaml”文件进行定制。

"weasel.yaml"用来修改Rime的常规设置，定制外观。

"symbols.yaml"用来对应键盘上对应的符号，一般情况下标点符号都是从"default.yaml"导入，而"default.yaml"的符号又来自"symbols.yaml"。

在用户文件夹创建 要定制的文件主体名.custom.yaml如default.custom.yaml
在此文件中的设定将取代源文件的设定

```yaml
patch:
  "一級設定項/二級設定項/三級設定項": 新的設定值
  "另一個設定項": 新的設定值
  "再一個設定項": 新的設定值
  "含列表的設定項/@n": 列表第n個元素新的設定值，從0開始計數
  "含列表的設定項/@last": 列表最後一個元素新的設定值
  "含列表的設定項/@before 0": 在列表第一個元素之前插入新的設定值（不建議在補靪中使用）
  "含列表的設定項/@after last": 在列表最後一個元素之後插入新的設定值（不建議在補靪中使用）
  "含列表的設定項/@next": 在列表最後一個元素之後插入新的設定值（不建議在補靪中使用）
  "含列表的設定項/+": 與列表合併的設定值（必須爲列表）
  "含字典的設定項/+": 與字典合併的設定值（必須爲字典，注意YAML字典的無序性）
```

例如，在`default.yaml`中，每页候选数为:

```yaml
menu:
  page_size: 5
```

在用户目录建立文档 `default.custom.yaml` ，修改每页候选数:

```yaml
patch:
  "menu/page_size": 9
```

# 配置

## 设置同步文件夹

```yaml
#User/installation.yaml
添加：
sync_dir: 'D:\App\Rime\RimeSync'
```
## 词库

### 挂载扩充词库

1. 新建普通词库，文件命名格式为 `<词库名>.dict.yaml`。

示例：朙月拼音 AV 女优词库 `luna_pinyin.av.dict.yaml`

```yaml
# 日本 AV 女优

name: luna_pinyin.av  # 要和文件名一致
version: "2021.12.21"
sort: by_weight
use_preset_vocabulary: false
...
                              # 此处空一行
三上悠亞  san shang you ya  1  # 汉字和编码用 Tab 键间隔，拼音之间用空格键
```

2. 汇总词库
打开 `luna_pinyin.extended.dict.yaml`，将词库名添加。
示例：AV 女优词库 `luna_pinyin.av.dict.yaml` 即输入 `luna_pinyin.av`。
```yaml
name: luna_pinyin.av  # 要和文件名一致
version: "2021.12.21"
sort: by_weight
use_preset_vocabulary: false
import_tables:
  - luna_pinyin
  - luna_pinyin.av
  - luna_pinyin.chat
  - luna_pinyin.sogou
```
3. 词库载入
打开 `luna_pinyin_simp.custom.yaml`，载入中英文词库，还可以修改英文候选词位置、Emoji 显示注释等。如果是双拼在找到对应`*.custom.yaml`文件
```yaml
patch: 
    "translator/dictionary": luna_pinyin.extended
```
```yaml
patch:
  # 启用罕见字過濾
  engine/filters:
    - simplifier
    - simplifier@emoji_conversion
    - uniquifier
    - charset_filter@gbk # (※3) GBK 过滤
    - single_char_filter

  emoji_conversion:
    opencc_config: emoji.json
    option_name: show_emoji
    tags: abc
    #tips: all    # Emoji 显示注释

  # 改写拼写运算，含英文的词汇（luna_pinyin.cn_en.dict.yaml）不影响简拼
  "speller/algebra/@before 0": xform/^([b-df-hj-np-tv-z])$/$1_/

  # 载入朙月拼音扩充词库
  "translator/dictionary": luna_pinyin.extended

  # 加载easy_en依赖
  "schema/dependencies/@1": easy_en
  # 载入翻译英文的码表翻译器，取名为 english
  "engine/translators/@4": table_translator@english
  # english翻译器的设定项
  english:
    dictionary: easy_en
    spelling_hints: 9
    enable_completion: false # 是否启用英文输入联想补全
    enable_sentence: false # 混输时不出现带有图案的英文
    initial_quality: -0.5 # 英文候选词的位置, 数值越大越靠前。
```

### 用户自定义词库
文件命名为`custom_*.txt`
格式为
```txt
中州韻輸入法引擎	rime	3
Rime Input Method Engine	rime	2
http://code.google.com/p/rimeime/	rime	1
星際我爭霸	starcraft
```

打开 `luna_pinyin_simp.custom.yaml`。如果是双拼在找到对应`*.custom.yaml`文件
```yaml
custom_phrase:
    dictionary: ""
    user_dict: custom_phrase
    db_class: stabledb
    enable_completion: false
    enable_sentence: false
    initial_quality: 1
```

## [default.custom.yaml](https://github.com/keter1228/myRime/wiki/default.custom.yaml)

## [luna_pinyin.custom.yaml](https://github.com/keter1228/myRime/wiki/luna_pinyin.custom.yaml)

## [double_pinyin_flypy.custom.yaml](https://github.com/keter1228/myRime/wiki/double_pinyin_flypy.custom.yaml)

## [mysymbols.yaml](https://github.com/keter1228/myRime/wiki/mysymbols.yaml)
