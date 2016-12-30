##Index.cshtml
SPA uygulamalari içinde çalişabilecekleri bir index sayfasina ihtiyac duyarlar.

MVC uygulamaları için minimal index sayfasi aşagidaki gibi olabilir.

    <html>
    <head>    
    	<link href="~/Content/css/site.css" rel="stylesheet" />
        <title ng-bind-template="{{appTitle}}"></title>
    </head>
    <body>   
        <ui-view name="shell"></ui-view>
        <script src="~/app/rota/core/require.js" data-main="/app/rota/config/main">
    </body>
    </html>

Aşagidaki kod shell page'i (Header,Body,Footer) yükler.

    <ui-view name="shell"></ui-view>

####Loading Icon

Index page üzerine dosyalar yüklenirken infinite progress bar veya ajax loading icon ekleyebilirsiniz.Sadece container element'inin adını `progressBar` vermelisiniz.Dosyalar yüklenmesi bittikten sonra ilgili container DOM dan silinir.


##Global Environment Object

Rota framework'u server taraftan set edilen bazi konfigurasyon bilgilerine ihtiyaç duymaktadir.Bu bilgiler uygulama start olmadan global `window.__globalEnvironment` obje'sine set edilmelidir.Framework initiaalize olmadan set edilmelidir.


Örnek olarak aşağıdaki kod kullanılabilir,Value bilgileri server taraftaki configurasyon dosyalarından gelebilir. (web.config vs..)

    <script>
            (function(w) {                  
                var globalSettings = {
                    appVersion: "1.0.0",
                    debugging: true,
                    cacheBusting: "v=" +new Date()).getTime(),
                    clientId: "ci_test",
                    authority: "https://www.facebook.login.com/...",
                    allowAnonymousAccess: false,
                    elmahLoggingEnabled: false,
                    reportViewerUrl: "/Reports/ReportViewer.aspx",
                    reportControllerUrl: "api/report",
                    showModelDebugPanel: false,
                    antiForgeryTokenEnabled: false,
                    xDomPaths: {}
                }; 
                //Export
                w.__globalEnvironment = w.__globalEnvironment || globalSettings;
            })(this);
        </script>

###IGlobalEnvironment


####Parametreler

**appVersion :** Uygulama versiyonu.Production'da cacheBusting ile beraber js cache'leme için kullanılır.Debug modda unique deger atilarak cache'leme iptal edilir.
     
    appVersion: string,

> **ÖNEMLİ :** Production için her verisyonda farkli deger olmalıdır

**debugging :** Uygulamanın  debug mod olup olmadigi set edilir.Debug log bilgileri bu parametreye göre display edilir.

      debugging: boolean,

**cacheBusting :** JS cache'leme için kullanılan property'i. "v=" ** şeklinde tanımlanır.Production'da appVersion bilgisi "v=" + appVersion şeklinde set edilir.

**clientId :** OIDC provider clientId parametresidir

    clientId: string;

> Client Id ile detayli bilgi için [Security](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#security) servisine bakabilirsiniz

  
**authority :**OIDC provider authority endpoint bilgisi

    authority: string;

> Authority ile detayli bilgi için  [Security](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#security) servisine bakabilirsiniz


**allowAnonymousAccess :** Uygulamaya anouymous girişi engelleyerek uygulamayi secure yapar.

    allowAnonymousAccess: boolean;
  
  **elmahLoggingEnabled:** Client tarafta olusan exception'leri elmah'yazar.Şu anda kullanılmamaktadir.
  
       elmahLoggingEnabled: boolean;

   
   **elmahLoggingUrl :**Elmah controller endpoint bilgisi
   
    elmahLoggingUrl?: string;

**reportViewerUrl :** SSRS raporlarını modal pencerede göstermek için server taraftaki report viewer ASPX dosyasi path'i

    reportViewerUrl?: string;
    
**reportControllerUrl :** SSRS raporlarını download edebilmek için kullanılan rapor controller'in endpoint bilgisi

    reportControllerUrl?: string;
  
**showModelDebugPanel :** Debug zamanında model bilgisini monitor edebilmek için kullanılan helper window'u acar.

    showModelDebugPanel?: boolean;

**antiForgeryTokenEnabled :** Sayfalarda antiforgeryToken kullanımını aktive eder.
  
    antiForgeryTokenEnabled?: boolean;
    
**xDomPaths :** Farkli domain'leri birbiri ile çalışabilmesi için key/value dictionary şeklinde set edilen RequireJS path bilgisi.

    xDomPaths?: { [index: string]: string };


Örnek 


    xDomPaths: { alpdom: 'http://localhost:48626', testdom: 'http://localhost:44241' }

> Not : Cross origin çalışma ile ilgili [Cross Origin](https://github.com/BimarBilgiIslem/rota-spa/wiki/Cross-origin-%C3%A7al%C4%B1%C5%9Fma) sayfasına bakabilirsiniz