# カスタムシリアライザ、デシリアライザ

**org.yipuran.json.modules** パッケージ配下に以下のデシリアライザ
及び、シリアライザを提供する。

| 種別 |　class　| 対象 |
|:---|:-----|:-----|
|デシリアライザ|EpochDatetimeDeserializer| エポックミリ秒（秒）→ LocalDateTime|
|デシリアライザ|EpochSqlTimestampDeserializer|エポックミリ秒（秒）→ java.sql.Timestamp|
|デシリアライザ|SqlTimestampDeSerializer|時刻文字列 → java.sql.Timestamp|
|シリアライザ|SqlTimestampSerializer|java.sql.Timestamp|

エポック時刻のデシリアライザは、値がエポック秒 の場合、1000を積算してデシリアライズする。
エポック秒 かミリ秒の判定は、数値の桁数で判定する。
