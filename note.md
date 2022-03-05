# Note.

## UnrecognizedPropertyException 回避

**com.fasterxml.jackson.databind.DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES**
を使う方法

```java
ObjectMapper mapper = new ObjectMapper()
                     .disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
```
デシリアライズ先のクラスで対応する場合
@JsonIgnoreProperties(ignoreUnknown=true)

#２文字目が大文字の CamelCase のJSON
```json
{
  "firstName": "太郎" ,
  "lastName": "山田" ,
  "uId": "102401"
}
```
Java Bean
```Java
import lombok.Data;
@Data
public class UserInfo{
	private String firstName;
	private String lastName;
	private String uId;
}
```
**JsonAutoDetect.Visibility と PropertyAccessor で例外を回避**
```java
import com.fasterxml.jackson.annotation.JsonAutoDetect.Visibility;
import com.fasterxml.jackson.annotation.PropertyAccessor;

ObjectMapper mapper = new ObjectMapper()
                  .setVisibility(PropertyAccessor.ALL, Visibility.NONE)
                  .setVisibility(PropertyAccessor.FIELD, Visibility.ANY);
UserInfo userinfo = mapper.readValue(jsontxt, UserInfo.class);
```
ただし、DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES　と併用するのは意味がない
