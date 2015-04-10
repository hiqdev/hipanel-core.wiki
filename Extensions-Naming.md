Extensions naming
-----------------

|_. Package                     |_. Type         |_. NameSpace              |_. Comments                                                       |
|:-----------------------------:|:--------------:|:------------------------:|:----------------------------------------------------------------:|
| ** === hiSite === ** |
| [[hiqdev/hisite]]             | site           | hisite                   | Свой неймспейс                                                   |
| [[hiqdev/hisite-theme-ah]]    | theme plugin   | hisite/themes/ah         | Используем theme/s чтобы показать что это тема интерфейса        |
| [[hiqdev/hisite-theme-ah-ny]] | theme plugin   | hisite/themes/ah/ny      | Темы должны наследоваться                                        |
| [[hiqdev/yii2-theme-manager]] | yii2-extension | hiqdev/thememanager      | В yii2 все неймспейсы маленькими буквами без подчерков.
                                                                              Возможно в этом что-то есть. Несмотря на то, что PHP позволяет.  |
| [[hiqdev/yii2-hicart]]        | yii2-extension | hiqdev/hicart            |                                                                  |
|_\4<. === hiPanel.com ===                                                                                                                     |
| [[hiqdev/hipanelcom]]         | site           | hipanelcom               | У того что является сайтом, в названии пакета должны быть только
                                                                              буквы и цифры. Чтобы можно было делать dev-сайты.
                                                                              Например: sol-panelcom-master                                    |
|_\4<. === hiPanel ===                                                                                                                         |
| [[hiqdev/hipanel]]            | site           | hipanel                  | Свой неймспейс                                                   |
| [[hiqdev/hipanel-ajenti]]     | plugin         | hipanel/ajenti           | Только плагины к hipanel должны начинаться с hipanel             |
| [[hiqdev/hipanel-module-cdn]] | module plugin  | hipanel/modules/client   | Используем module/s чтобы показать что это модуль                |
| [[hiqdev/hipanel-theme-ah]]   | theme plugin   | hipanel/themes/ah        | Темы для сайта и панели несовместимые, но тема для панели
                                                                              должна наследовать тему для сайта. Брать оттуда логотип и т.д.   |
| owner/hipanel-coolstuff       | foreign plugin | owner/coolstuff          | Плагин от сторонних разработчиков. Имя начинается с hipanel
                                                                              потому что это плагин, но неймспейс на их усмотрение, не hipanel |
| [[hiqdev/hipanel-billing-cdn]]| billing plugin | hiapi/hibilling/cdn      | Расширение биллинга                                              |
|_\4<. === hiApi ===                                                                                                                           |
| [[hiqdev/yii2-hiapi]]         | yii2-extension | hiqdev/hiapi             | Не плагин к панели, поэтому не hipanel                           |
| [[hiqdev/yii2-hiresource]]    | yii2-extension | hiqdev/hiresource        | Думать над названием ...                                         |
| [[hiqdev/hiapi-tool-evo]]     | tool           | hiapi/tools/evo          |                                                                  |
|_\4<. === hi3a ===                                                                                                                            |
| [[hiqdev/hi3a]]               | site           | hi3a                     | Свой неймспейс                                                   |
| [[hiqdev/hi3api]]             | api            | hiapi/hi3a               | или hi3a/api или hiapi/hi3a надо подумать                        |
| [[hiqdev/yii2-hi3a-authclient]]|yii2-extension | hi3a/authclient          | Независимое yii2 расширение, может быть использовано за
                                                                              пределами hi3a - поэтому начинается с yii2. Но это часть hi3a -
                                                                              поэтому неймспейс под hi3a, хотя на самом деле используется
                                                                              не в hi3a, а в панели                                            |
| [[hiqdev/yii2-abac]]          | yii2-extension | hi3a/abac                | Тоже часть hi3a, но может использоваться и за его пределами,
                                                                              поэтому - yii2 extension, с перспективой войти в ядро yii2       |
|_\4<. === hiBilling ===                                                                                                                       |
| [[hiqdev/hibilling]]          | api            | hiapi/hibilling          |                                                                  |
|_\4<. === hiDomains ===                                                                                                                       |
| [[hiqdev/hidomains]]          | api            | hiapi/hidomains          |                                                                  |
| [[hiqdev/hiapi-tool-r01]]     | tool           | hiapi/tools/r01          |                                                                  |
| [[hiqdev/hiapi-tool-enom]]    | tool           | hiapi/tools/enom         |                                                                  |
|_\4<. === hiServers ===                                                                                                                       |
| [[hiqdev/hiservers]]          | api            | hiapi/hiservers          |                                                                  |
| [[hiqdev/hiapi-tool-ah]]      | tool           | hiapi/tools/ah           |                                                                  |
| [[hiqdev/hiapi-tool-amazon]]  | tool           | hiapi/tools/amazon       |                                                                  |
|_\4<. === hiHosting ===                                                                                                                       |
| [[hiqdev/hihosting]]          | api            | hiapi/hosting            |                                                                  |
