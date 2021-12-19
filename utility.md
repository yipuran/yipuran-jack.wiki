## ユーティリティ
yipuran-jack で提供するユーティリティ類は、
**org.yipuran.json.util**　で提供する。

| クラス  |  説明    |
|:-----------------------|:----------------------------------|
| ReturnObjectMapper  |  ObjectMapper を Consumerで処理した結果を取得 |
|  JackUtil      |  ユーティリティ処理   |

### ReturnObjectMapper
- ObjectMapper に対して Consumer 処理をして、処理後のObjectMapperを返す

```java
ObjectMapper mapper ＝ ReturnObjectMapper.of()
.with(e->e.setPropertyNamingStrategy(PropertyNamingStrategies.LOWER_CAMEL_CASE))
.get(new ObjectMapper());
```

### JackUtil
- 現在、以下のstaticメソッドを提供する。

|  メソッド名 |  説明    |
|:-----------------------|:----------------------------------|
| getObjectMapper  |  ２文字目大文字でも UnrecognizedPropertyException を起こさない ObjectMapperを生成     |
| getObjectMapperWithrSnake  | SnakeCase (小文字)　の JSONキーに対応する ObjectMapperを生成  |
| getObjectMapperWithUpperSnake  | SnakeCase (大文字)　の JSONキーに対応する ObjectMapperを生成   |
