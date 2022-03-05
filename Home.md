# yipuran-jack Wiki
Jackson Java JSON-processor 処理をサポートする使用方法

## Java-doc
[yipuran-jack-doc.zip](https://github.com/yipuran/yipuran-jack/files/7739305/yipuran-jack-doc.zip)

# JSON読込みサポート
- Jackson JSONデータバインド JsonNode を利用した解析として**JsonNodeParse** を提供する。
**<span style="color: #0000cd">org.yipuran.json.JsonNodeParse</span>**

## JSON読込 key-value BiConsumer
JSONを読込み、JSONキーと値（Object）の BiConsumer を生成
| JsonNodeParse　BiConsumerメソッド一覧 |
|:--|
|**public void readJson(String jsontxt, BiConsumer<String, Object> biconsumer)**|
|**public void readJson(InputStream in, BiConsumer<String, Object> biconsumer)**|
|**public void readJson(JsonNode node, BiConsumer<String, Object> biconsumer)**|

JSONキー文字列の書式は、階層区切りを **"."** 文字、配列は、**[n]** によるインデックス表記である。
例）
```json
{
   "A": {
       "A1":12
   },
   "B" : [
       { "C" :"c1" },
       { "C" :"c2" }
   ]   
}
```
| key | value |
|:----|:------|
|**A.A1**|  12|
|**B[0].C**| c1|
|**B[1].C**| c2|

## JsonNode 取得
JSONを読込み、JSON解析の主体となるJsonNode（ノード）を生成する
| JsonNodeParse　JsonNode取得メソッド一覧 |
|:--|
|**public JsonNode readTree(String jsonstr)**|
|**public JsonNode readTree(InputStream in)**|

ObjectMapper の readTree をラップしている。更にJSONに誤りがある時の JsonProcessingException、JsonProcessingException は、throws 宣言がなく
RuntimeException で throw するようになっている。

## JsonNode 探索 key-JsonNode BiConsumer
JsonNode を読込み、JSONキーとJsonNode の BiConsumer を生成

| JsonNodeParse　BiConsumerメソッド一覧 |
|:--|
|**public void each(JsonNode node, BiConsumer<String, JsonNode> biconsumer)**|

## JSON読込 Stream 生成
JSON key-value の Stream 、key-JsonNode の Stream 生成がある。
| JsonNodeParse　Stream生成メソッド一覧 |
|:--|
|**public Stream<Entry<String, Object>> stream(String jsontxt)**|
|**public Stream<Entry<String, Object>> stream(InputStream in)**|
|**public Stream<Entry<String, Object>> stream(JsonNode node)**|
|**public Stream<Entry<String, JsonNode>> nodeStream(JsonNode node)**|

## デシリアライザの登録
- JSONキー正規表現一致に対するデシリアライザの登録を行い、
解析される結果の **Object** が全て、JSONキー正規表現に一致する場合、デシリアライザ指定のクラスで生成される。

| JsonNodeParse　デシリアライザの登録メソッド |
|:--|
|**public JsonNodeParse addDeserilaize(Pattern ptn, Function<JsonNode, Object> deserializer)**|
例）日付文字列→ LocalDate
```json
{
   "days" : [ "2021-08-15", "2021-08-16", "2021-08-17" ]
}
```
addDeserilaize 呼び出し例
```java
JsonNodeParse jp = new JsonNodeParse();
jp = jp.addDeserilaize(Pattern.compile("^days\\[\\d+\\]$"), j->LocalDate.parse(j.asText()));
jp.stream(jsonstr).forEach(e->{
    // e.getKey()   ＝　'days[0]' , 'days[1]' , 'days[2]'
    // e.getValue() ＝ LocalDate
});
```

---
#### [カスタムシリアライザ、デシリアライザ](customserializer)
#### [JSONマージ](jsonmerge)
#### [データバインド](databind)
#### [ユーティリティ](utility)
#### [ノート](memo)
