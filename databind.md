## データバインド
yipuran-jack で提供するデータバインドは、
**org.yipuran.json.databind**　で提供する。

| UpperSnakeCaseStrategy  |  大文字の Snake Case の Strategy  |
|:-----------------------|:----------------------------------|


### UpperSnakeCaseStrategy
- 大文字の SnakeCase Jsonキーで、Javaオブジェクトの属性が CamelCase の場合のマッピングです。

使用例
```Java
ObjectMapper mapper = new ObjectMapper();
mapper.setVisibility(PropertyAccessor.ALL, Visibility.NONE);
mapper.setVisibility(PropertyAccessor.FIELD, Visibility.ANY);

mapper.setPropertyNamingStrategy(new UpperSnakeCaseStrategy());
```

**com.fasterxml.jackson.databind.PropertyNamingStrategies** の他のケースをまとめると。
| PropertyNamingStrategies.  |  JSON の書式                             |
|:-----------------------|:----------------------------------|
| KEBAB_CASE  |  ケバブケース   |
|  LOWER_CASE  |   区切り文字無し All letters are lowercase   |
|  LOWER_CASE  |   区切り文字無し All letters are lowercase   |
|  SNAKE_CASE  |   Snake case (全て小文字 )   |
|  LOWER_CAMEL_CASE | CAMEL case （先頭は小文字）            |
|  UPPER_CAMEL_CASE | CAMEL case （先頭も大文字 ）           |
