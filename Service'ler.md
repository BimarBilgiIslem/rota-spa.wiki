#Logger

Bu servis,kullanıcıyı herhangi bir işlem hakkında bilgilendirmek için kullanılır.Controller üzerinde `this.logger` şeklinde bu servise ulaşalır

3 farklı tipi vardır.

 1. [Toastr](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L77)
 2. [Notification](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L82)
 3. [Console](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L101)

Tüm logger servisleri [IBaseLogger](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L67) interface'ini implemente eder.

 - log
 - info
 - error
 - warn
 - success

methodları her logger servisi için gecerlidir.Tüm methodlar parametre olarak [ILog](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L24) object'i alır.

> log methodu sadece Console logger'da anlamlıdır

###ILog

**[message :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L28)** [String] Kullanıya verilecek mesaj bilgisidir.HTML template olarak tanımlanabilir.Zorunludur

    message: string;

**[title:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L32)** [String] Kullanıya verilecek mesajin başlık text kısmıdır.Zorunlu değildir.

    title?: string;

**[data :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L36)** [Object] Console logger tarafindan kullanılır.Object debug yapamak amaciyla kullanilir.Zorunlu değildir


    data?: any;

[**isSticky** :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.interface.ts#L40) [Boolean] Toastr ve Notification logger için,mesajları yapişkan yapar.Kullanıcı özellikle kaldırmadikça ekranda durur.Zorunlu değildir

     isSticky?: boolean;


###Toastr

[ThirdParty "Toastr"](https://github.com/CodeSeven/toastr) kütüphanesini kullanır.[LoggerConfig](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/logger.config.ts)'te belirtilen timeout süresi boyunca ekranda kalır.Default sürelere [constants](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/constants.ts#L188) servisinden bakabilirsiniz

Örnek:

    this.logger.toastr.success({message:'Are you the six fingered man?'});


![enter image description here](https://dl.dropboxusercontent.com/u/31471810/toastr.PNG)


###Notification

Sayfa'nın üst kısmına aşagidaki gibi mesaj alanı açarak,kullanıcıyı bilgilendirir.Kapanması için kullacının (X) butonundan kapatması gereklidir.

    this.logger.notification.info({message:'Bu sayfa okuma amaçlıdır,değişiklik yapamazsınız !'});

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/notfication.PNG)

###Console

[Angular log](https://docs.angularjs.org/api/ng/service/$log) servisini kullanır.Verilen mesajlar developer tools/console'da çıkar.Sadece *development* sürecinde mesajlar verilir.


***

#Routing

Bu servis,state navigation ve menu yönetimi için kullanılır.Controller'da `this.routing`şeklinde erişilebilir.

###Methodlar

**[addMenus :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L213)** [Method] Bu method verilen [menu](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L124) dizi bilgisine göre,[hiyerarşik menü](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L93) yapısı oluştur ve state bilgilerini register eder. [rtMenu](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/directives/rtMenu.ts) directive'i ile de menüler render olur.

    addMenus(states: IMenuModel[]): IRouting;

####Parametreler
[states :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L124) [IMenuModel[]] State/Menu model dizisi.


#####[IMenuItem](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L26)

 - *title*?: [string] Menü caption bilgisi
 - *titIe18N*?: [string] Menu localized key caption bilgisi
 - *order*?: [number] Menü'nün hangi sırada gösterileceği bilgisi
 - *menuIcon*?: [string] [font-awesome](http://fontawesome.io/) icon bilgisi
 - *menuUrl*? :[string] Eğer menü custom bir URL olması isteniyorsa bu property kullanılır
 - *isStickyTab*?: [boolean] Sayfayı sticky olarak işaretler.Genel olarak [rtTabs](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rttabs) directive'i ile beraber kullanılır.
 - *startGroup*?: [boolean] Menu render'in önce Bootstrap dropdown seperator class'ini ekler
 - *parentId*?: [number] Üst menu id'si.Eger null/defined olması durumunda rootMenu olarak ayarlanır.
 - *isMenu*?: [boolean] MenuItem'in menudeki görünürlüğünü ayarlar.*Varsayilan false*
 - *state*?: [string] State adi.Tüm state name'leri **shell**.* ile başlamalı.CRUD ve listeleme sayfaları için **shell.content**.* ile başlamalıdır.
 - *isFullScreen*?: [boolean]  Sayfayi fullScreen olarak açar.*Varsayilan false*
 - *shortCut*?: [string] Menu'ye kısayol ataması yapar
 - *isQuickMenu*?: [boolean] Menüyü quickmenu olarak işaretler.*Varsayilan false*
 
 ![enter image description here](https://dl.dropboxusercontent.com/u/31471810/quickmenu.PNG) 






Menu'leri tanımlarken bazı kurallara dikkat etmelisiniz

 - id parametresi zorunludur ve Unique olmalidir.DB den populate edilen menuler için identifier alani olabilir.
 - parentId property'si hiyerarşik yapının ilişkisini tutar.Null/undefined  olması bu menunun rootMenu olucagini ifade eder.
 - menuIcon bilgisi font-awesome icon bilgisidir ve "fa-" dan sonra gelen key bilgisidir.
 - ControllerURL tanımlanmaz ise ve controller bilgisi tanımlı ise,templateURL dizininde controller dosyası aranır.
 - Bu method *startup.ts* run phase'de çalıştırılması uygundur


>Edukkan uygulamasındaki [menu ekleme örnegini](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/startup.ts#L24) inceleyebilirsiniz.


*Return Type: [IRouting](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L179)*

----------

**[current :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L207)** [Object] Aktif state bilgisini verir

    current: IRotaState;


**[currentUrl:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L187)** [String] Aktif olan state'in relative URL bilgisini verir.

    currentUrl: string;

**[states :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L191)** [IMenuModel[]] addMenus methodun'dan verilen orjinal state bilgileridir.

    states: IMenuModel[];

**[menus:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L195)**  [Array] Verilen state dizisine göre olusturulan hiyerarşik menu yapısı.

    menus: IHierarchicalMenuItem[];


**[activeMenu:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L203)** [Object] Aktif menü bilgisini verir.

    activeMenu: IHierarchicalMenuItem;


**[go :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L221)** [Method] $state servisini kullanarak state transition işlemi yapar.


     go(state: string, params?: any, options?: ng.ui.IStateOptions): ng.IPromise<any>;

>  [`$state.go`](https://github.com/angular-ui/ui-router/wiki/Quick-Reference#stategoto--toparams--options) wiki'sine ayrıntili bilgi için göz atabilirsiniz.


**[reload :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L226)** [Method] Aktif state'i tekrar yükler.


    reload(): ng.IPromise<any>;

>  [`$state.go`](https://github.com/angular-ui/ui-router/wiki/Quick-Reference#stategoto--toparams--options) wiki'sine ayrıntili bilgi için göz atabilirsiniz.


**[start:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L232)** [Method] Menuler eklendikten sonra hangi state'in açılış sayfası olucagini ifade eder.


    start(stateName: string, params?: any): void;

> Bunun yerine [App.setHomePage()](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/app.interface.ts#L81) methodunu kullanmak daha uygundur

**[getUrlByState :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L238)** [Method] Bu method verilen state bilgisini ve param degerine gore,URL bilgisini getirir

    getUrlByState(stateName: string, params?: any): string;

> [$state.href](https://github.com/angular-ui/ui-router/wiki/Quick-Reference#statehrefstateorname--params--options) methodunu inceleyebilirsiniz

**[isActive:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/routing.interface.ts#L250)** [Method] Parametre olarak verilen state'in aktif olup olmadigi bilgisini döndürür

     isActive(stateName: string, params?: any, includes?: boolean): boolean;

####Parametreler
stateName: [string] Aktifliği kontrol edilecek olan state'in adi
params : [object] State params
includes?: [boolean] True olması durumunda,State hiyerarşik aktif state dizininde mi kontrolunü yapar.


***
