### \<convert></convert>の基本形
```xml
<convert>
    <rewrite column="名称" replace="E_*" value="G_" />
</convert>
```
一番シンプルな変換ルールパターンです。  
- 列名が**名称**である列の値を置換対象とする
- その値が**E_**で始まる場合に**E_**を**G_**に置換する

***

### とりあえず使いそうな変換ルール
#### 時刻の設定をはずす
```xml
<convert>
    <rewrite column="開始予定時刻" value="" />
    <rewrite column="遅延監視:開始時刻" value="" />
    <rewrite column="遅延監視:終了時刻" value="" />
</convert>
```
このようにすると、３つの列についての時刻設定をブランクにして時刻設定をはずすことができます。

#### 定義有効開始日
```xml
<convert>
    <search column="定義有効開始日" value="*" />
    <rewrite column="定義有効開始日" value="20140101" />
</convert>
```
このようにすると定義有効開始日を**20140101**に置換します。  
_\<search>_タグの**value="*"**がポイントで、このように指定することで  
「定義有効開始日に何か値があれば」という対象条件が設定できます。  
もしも、下のxmlのように_\<search>_タグを指定しない場合は、定義有効開始日の  
指定されてないものにまで**20140101**が設定されてしまいます。
```xml
<convert>
    <rewrite column="定義有効開始日" value="20140101" />
</convert>
```
#### 名称の接頭辞の変換
```xml
<convert>
    <rewrite column="名称" replace="E_*" value="G_" />
</convert>
```
このようにすると、**名称**列の値が**E_**で始まる場合、その**E_**を**G_**に置換します。

#### 名称置換の特殊なパターン
```xml
<convert>
    <search column="名称" value="ww*"/>
    <search column="名称" value="st" range="6,7" />
    <rewrite column="名称" replace="st" value="wt" range="6,7" />
</convert>
```
このようにすると、名称が**ww**で始まって、かつ名称の6文字目から7文字目までが**st**である場合  
値の6文字目から7文字目の**st**を**wt**に置換します。  
この例のように_\<search>_タグを複数指定して、対象の絞込みを細かく指定することができます。

#### 複数のカラムや行を一括で変換するパターン
```xml
<convert>
    <rewrite value="gyg" column="ジョブ/ネット*" replace="eye*"/>
    <rewrite value="h2g" column="ジョブ/ネット*" replace="f2e*"/>
    <rewrite value="g2h" column="ジョブ/ネット*" replace="e2f*"/>
    <rewrite value="g" column="ジョブ/ネット*" replace="e*"/>
    <rewrite value="wyg" column="トリガ*" replace="wye*"/>
    <rewrite value="h2g" column="トリガ*" replace="f2e*"/>
</convert>
```
ネット.定義有効日.txtにはジョブ/ネット1, ジョブ/ネット2というように連番になっているカラムがありますが  
上の例のように変換ルールを定義することで、簡単なルールで一括置換することができます。
