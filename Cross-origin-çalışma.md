Aynı framework'ü kullanan farklı domain altında çalışan projeler uyumlu bir şekilde çalışmaktadir.Farkli domain'lerin OIDC ayarlarında [CORS cross-policy](https://identityserver.github.io/Documentation/docsv2/configuration/cors.html) olarak tanımlanmaları gerekiyor.

**Farklı bir domain'den resource yüklemek için (api,contorller,directive...)**

 [Global Environment Object](https://github.com/BimarBilgiIslem/rota-spa/wiki/Global-Environments#global-environment-object) ayarlarında xDomPaths de cross domain bilgileri key/value şeklinde tanımlı olmasi gerekiyor

Örnek 

    xDomPaths: { alpdom: 'http://localhost:48626'}

 Kullanacağimiz modulde`xdom` plugin'nini kullanmaliyiz.

Örnek :

    import "alpdom!ortak/directives/musteri";

Yukarıdaki örnekte,`http://localhost:48626/app/ortak/directives/musteri` directive dosyasi uygulamamıza eklenir.

> **ÖNEMLİ** : Eger yükledigimiz modullerde `api` bulunuyorsa ilgili api icerisinde moduleId tanımı yapılmasi zorunludur.Böylece o `api` içerisinde oluşan restful service request'leri absolute oluşacaktir

Örnek : 

    constructor(bundle: IBundle) {
            super(bundle, 'bkg', 'alpdom');
        }




