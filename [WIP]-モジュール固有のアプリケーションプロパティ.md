# モジュール固有のアプリケーションプロパティ
　Spring Boot では application.properties または application.yml ファイルを用意することでアプリケーションプロパティをファイルで定義できます。


## ファイル形式
　Spring Boot ではアプリケーションプロパティファイルは properties と yaml の両方の形式に対応していますが、可能な限り yaml を使用します。  
　プロパティファイルで日本語を使用する場合、は native2ascii を使用するか IDE の機能が必要となりますが、YAML 形式であればこのようなことはありません。  

## モジュール固有のプロパティを定義
　各レイヤ層を Maven Module として分割するため、プロパティもモジュールを超えてはなりません。  
　そのために application.yml を各モジュールごとに分割します。

### モジュール固有のプロパティファイルの配置
```
volvox/
    app/
        application/
            src/main/resources/config/
                application.yml          ... アプリケーション層サブモジュールのプロファイル共通のプロパティファイル
                application-dev.yml      ... アプリケーション層サブモジュールの dev プロファイルのプロパティファイル
                application-stg.yml      ... アプリケーション層サブモジュールの stg プロファイルのプロパティファイル
                application-prd.yml      ... アプリケーション層サブモジュールの prd プロファイルのプロパティファイル
        domain/
            src/main/resources/config/
                domain.yml               ... ドメイン層サブモジュールのプロファイル共通のプロパティファイル
                domain-dev.yml           ... ドメイン層サブモジュールの dev プロファイルのプロパティファイル
                domain-stg.yml           ... ドメイン層サブモジュールの stg プロファイルのプロパティファイル
                domain-prd.yml           ... ドメイン層サブモジュールの prd プロファイルのプロパティファイル
        infrastructure/
            src/main/resources/config/
                domain.yml               ... インフラ層サブモジュールのプロファイル共通のプロパティファイル
                domain-dev.yml           ... インフラ層サブモジュールの dev プロファイルのプロパティファイル
                domain-stg.yml           ... インフラ層サブモジュールの stg プロファイルのプロパティファイル
                domain-prd.yml           ... インフラ層サブモジュールの prd プロファイルのプロパティファイル
```


### モジュール固有のプロパティファイルの読み込み
#### アプリケーション層
```java
```
