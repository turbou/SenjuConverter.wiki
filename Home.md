変換ルールフォーマット  
```xml
<?xml version="1.0" encoding="Shift-JIS"?>
<rule version="1.0.0">
    <message>
        <endWarning>ここに変換終了時の注意事項を書くことができます。</endWarning>
    </message>
    <sites>
        <site id="S1_ST-WEEK" name="S1-平" validDateKey="S1" mergeGroup="S1">
            <rule>
                <!-- システム.txt -->
                <system>
                    <convert />
                </system>
                <!-- ネット.定義有効日.txt -->
                <net>
                    <convert />
                </net>
                <!-- ジョブ.txt -->
                <job>
                    <convert />
                </job>
                <!-- トリガ.txt -->
                <trigger>
                    <convert />
                </trigger>
            </rule>
        </site>
    </sites>
</rule>
```
