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
## 自定义用户词典


## [default.custom.yaml](https://github.com/keter1228/myRime/wiki/default.custom.yaml)

## [luna_pinyin.custom.yaml](https://github.com/keter1228/myRime/wiki/luna_pinyin.custom.yaml)

## [double_pinyin_flypy.custom.yaml](https://github.com/keter1228/myRime/wiki/double_pinyin_flypy.custom.yaml)

## [mysymbols.yaml](https://github.com/keter1228/myRime/wiki/mysymbols.yaml)
