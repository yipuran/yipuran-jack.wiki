# JSONのマージ

## **<span style="color: #0000cd">org.yipuran.json.JsonClip**
数種類のマージ方法を担うクラスとして、マージ先JSONを指定するクラス
**JsonClip**を提供します。

### コンストラクタ
|  code  | 説明|
|:---|:-----|
| public JsonClip(JsonNode node)    |  JsonNode 指定    |
| public JsonClip(String jsonstr)    |  JSONテキスト指定    |
| public JsonClip(InputStream in)    |  InoutStream 指定    |

### メソッド
|  code  | 説明|
|:---|:-----|
| public String update(String jsontext)    | 同じキーがマージ先に存在する場合、マージ先の値は保持されずに上書きされる    |
| public JsonNode update(JsonNode node)   | 同上   |
| public String updateArrayMerge(String jsontext)   |  同じキーがマージ先に存在する場合、マージ先の値は保持されずに上書きされるが、配列である場合、配列に追加でマージされる。 |
| public JsonNode updateArrayMerge(JsonNode node)  | 同上     |
| public String merge(String jsontext)  | 同じキーがマージ先に存在する場合、上書きではなく配列として追加するマージが実行される。マージ先が配列ではない場合で同じキーのマージは、配列に変更されることに注意。  |
| public JsonNode merge(JsonNode node)  |   同上    |


### static メソッド
|  code  | 説明|
|:---|:-----|
| public static JsonNode update(JsonNode baseNode, JsonNode upNode)  | 同じキーがマージ先に存在する場合、マージ先の値は保持されずに上書きされる   |
| public static JsonNode updateArrayMerge(JsonNode baseNode, JsonNode upNode)   |  同じキーがマージ先に存在する場合、マージ先の値は保持されずに上書きされるが、配列である場合、配列に追加でマージされる。 |
| public static JsonNode merge(JsonNode baseNode, JsonNode upNode)   |  同じキーがマージ先に存在する場合、上書きではなく配列として追加するマージが実行される。 |
