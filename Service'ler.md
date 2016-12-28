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

#Security

Uygulama güvenliği ile ilgili işlemlerin olduğu servis'tir."Security" service adını vererek inject edilebilir.

> Authentication için [OpenID Connect(OIDC)](http://openid.net/) protokolü  kullanılmaktadır..Net implementasyonu için [Identity Server 3](https://github.com/IdentityServer/IdentityServer3) kullanılmaktadır.Flow *Implicit flow*'dur.Ayrıntılı bilgi için IdentityServer [dokümantasyonuna](https://identityserver.github.io/Documentation/docsv2/) bakabilirsiniz

Rota'yı *secure* yapmak için [Global Environments](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/config.interface.ts#L5)' tan [allowAnoynmousAccess](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/config.interface.ts#L29) ayarını false yapmak gerekiyor.*Varsayilan true*.Tabi kullanılan restful service'lerde aynı şekilde secure olarak işaretlenmesi gerekiyor.

Temel olarak OIDC 'in 3 tane ayarı vardir ve bu ayarların 2 si [Global Environment'ta](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/config.interface.ts#L5) diğeri [SecurityConfig'de](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.config.ts) set edilmektedir

 1. Authority
 2. ClientId
 3. *Scope*

Uygulama login olduktan sonra,OIDC token endpoint'ten dönen `id_token` bilgisi ve `access_token` bilgisi localStorage'a eklenir.`id_token` bilgisine göre kullanıcı claim bilgileri extract edilir ve servis üzerindeki [currentUser](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L98) property'sine set edilir. currentUser ayrıca value provider olarak ta register edilerek,tüm uygulama genelinde **CurrentUser** adıyla inject edilip kullanıcı claim bilgilerine ulaşılabilir.

`access_token` bilgiside her restful service requestinin header/Authorization kısmına eklenir.


###Properties & Methods

**[currentUser:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L98)** [Object] Kullanıcı claim bilgilerinden oluşan user profil bilgileri.*CurrentUser* value provider kullanılarak da User bilgilerine ulaşılabilir.

    currentUser: IUser;

**[currentCompany :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L102)** [Object] Kullanıcı aktif şirket bilgileri.*CurrentCompany* value provider kullanılarakda aktif şirket bilgilerine ulaşılabilir.

    currentCompany: ICompany;

**[isAuthenticated:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L114)** [Boolean] Kullanıcı authenticated ise true döndürür

    isAuthenticated: boolean;


**[logOff:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L131)** [Method] Signout işlemi için bu method çağirilmalidir.

    logOff(): ng.IPromise<any>;


##Security Config

Authentication ile ilgili ayarların tutulduğu provider servisi'dir.

####Properties 

[**scope :**](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/constants.ts#L177) [string] Hangi resource & client için izin istenecegi bilgisidir.Varsayılan "openid rotauser rotaapi" şeklindedir.

> **rotauser scope** : Client user profile bilgileri  [IUser](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L145) üzerindeki temel claim bilgilerini barındırır.
> **rotaapi scope** : Server üzerindeki user claim bilgileridir.

    scope: string;

**[clientId :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L41)** [string] OIDC provider üzerinde kayıtlı client id bilgisi.GlobalEnvironment'tan set edilir

     clientId: string;

**[authority :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L45)** [string] OIDC token provider root url'sidir.GlobalEnvironment'tan set edilir.

    authority: string;


**[allowAnonymousAccess :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L49)** [boolean] Authentication'i aktif eder.Varsayilan false'.dir.GlobalEnvironment'tan set edilir.

    allowAnonymousAccess: boolean;


**[authorizedCompanies :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L53)** [Array] Kullanıcı'nin yetkili olduğu şirket bilgileridir.

      authorizedCompanies?: ICompany[];


**[defaultCompanyId :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L57)** [number] Aktif şirket id bilgisi.Bu bilgi startup.ts 'te config phase'de kullanıcı varsayilan aktif şirket bilgisini set etmek için kullanılır.
   

    defaultCompanyId?: number;


**[userProfile :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L61)** [object] Custom User profil bilgileri.Bu bilgiler ve IUser claim bilgileri extend olucaktir.Aşagidaki [örneği](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#kullan%C4%B1c%C4%B1-ve-%C5%9Eirket-bilgilerinin-extend-edilmesi) inceleyiniz.

    userProfile?: any; 

**[avatarUploadUri :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L65)** [string] Kullanıcı action menu'lerindeki "Avatar Resmi Değiştir" menusündeki server image upload uri bilgisidir.Eger null/undefined ise ilgili menu item invisible olur.

    avatarUploadUri?: string;

**[avatarUri :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L69)** [string] Kullanıcı avatar resmi data uri bilgisi.


     avatarUri?: string;

**[antiForgeryTokenEnabled:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L73)** Eger true yapılırsa,her menü değişiminde, antiForgeryTokenUrl property'sinde belirtilen url ye request çekerek header bilgisini gunceller.*Varsayilan false*

      antiForgeryTokenEnabled?: boolean;


##Security Helper Servisleri

**[CurrentUser :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.service.ts#L595)**[ \[IUser\]](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L145) Aktif kullanıcı bilgilerini içeren value servis. 

**[CurrentCompany :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.service.ts#L595)**[ \[ICompany\]](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/security.interface.ts#L162) Aktif şirket bilgilerini içeren value servis. 

###Kullanıcı ve Şirket bilgilerinin extend edilmesi

*CurrentUser* ve *CurrentCompany* bilgilerini proje ihtiyacina göre extend edebilirsiniz.Bunun için startup.ts dosyasında ilgili restful request'lerinden profile/company bilgilerini çektikten sonra,SecurityConfig üzerinde kullanıcı için userProfile,şirketler için authorizedCompanies değerlerini set etmeliyiz.

Örnek :

startup.ts dosyasına aşagidaki kodu ekleyip,profil/company bilgilerini server'dan yüklüyoruz

    import * as userprofile from 'optional!json!/api/kullaniciapi/getprofile!bust';

userProfile bilgisine göre yeni oluşacak user & company interface bilgilerini tanımlıyoruz.

    interface IServerUserProfile {
        companies?: IAcmeCompany[],
	    avatarDataUri?: string;
	    defaultCompanyId?: number;
	    ...
    }
    
    interface IAcmeUser extends IUser, IServerUserProfile {      
    }
    
    interface IAcmeCompany extends ICompany {
        //yeni alanlar...
    }

Tanımladığımız bu bilgilerle atamalarımızı aşagidaki gibi yapıyoruz.

    const companies = (userprofile as IServerUserProfile).companies;
    securityConfig.config.authorizedCompanies = companies;
    securityConfig.config.userProfile = userprofile;
    //Avatar settings
    securityConfig.config.avatarUploadUri = '/api/kullaniciapi/changeavatar';
    securityConfig.config.avatarUri = (userprofile as IServerUserProfile).avatarDataUri;


Bu şekilde CurrentUser servisini artık `IAcmeUser` ,CurrentCompany servisini `IAcmeCompany`   olarak kullanabilirsiniz.


##Kullanıcı Action Menüsü

CurrentUser ,authorizedCompaines ve CurrentCompany bilgileri aşagidaki image'daki gibi ekranda gösterilir.

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/companies.PNG)

> Tüm authectication süreci için Edukkan demo uygulamasındaki [startup.ts](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/startup.ts) dosyasını inceleyebilirisiniz


***

#Dialogs

Bu servis [bootstrap modal](http://angular-ui.github.io/bootstrap/#/modal) servisini kullanarak,kullanıcı interaction işlemleri için gerekli olan modal işlemleri implemente eder.Modal açma,confirm,progress,prompt,fileUpload,imageCropping gibi işlemler yapalabilir. `this.dialogs` şeklinde Controller'dan bu servise erişilebilir.


Aşagida tanımlı tüm modal methodların options bilgileri [IDialogOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L5) sınıfında türemiştir.Aşagida parametreler her modal için ortakdir

 - message : Modal de gösterilecek message bilgileri. (showModal hariç)
 - title : Modal header title bilgisi (showModal hariç)
 - okText : Positif button caption bilgisi (showModal hariç)
 - windowClass : Modala verilecek extra class bilgisi

> **Önemli :** Tüm modal pencereler sonuc olarak promise döndürür.Eger başarili kapatılırsa sonuc promise'i resolved,değilse rejected şeklinde promise'in state'ini set eder

###Methodlar

**[showReport:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L204)** Bu method ,modal pencere içerisinde rdp raporlarını göstermek için kullanılır.

    showReport(options: IReportOptions): ng.IPromise<any>;

####Parametreler

options : reportName ve reportViewerUrl parametrelerini içeren objedir.reportName rdp server name adidir.zorunludur.
*Return Type : Promise*


**[showDialog:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L209)** Basit bir modal pencere acar.

    showDialog(options: IDialogOptions): ng.IPromise<any>;
  Örnek

    this.dialogs.showDialog({ message: 'Hello world', title: 'Greeting' });

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/dialog.PNG)


**[showConfirm:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L214)** Kullanıcıdan onay almak için kullanılır.

 

    showConfirm(options: IConfirmOptions): ng.IPromise<any>;

 Örnek

    this.dialogs.showConfirm({ message: 'Are you six fingered man ?', title: 'Confirm six finger', okText: 'Yes its me', cancelText: 'Nop' });

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/confirm.PNG)


**[showProgress:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L219)** LogRunning işlemlerde kullanıcıyı ilerleme hakkında bilgi vermek için kullanılır
   


     showProgress(options: IProgressOptions): IProgressModalInstance;
Örnek

    const result = this.dialogs.showProgress({title: 'Bitmedi gitti..',percent : 50 });
    //IModalInstance percent oranı 100 yapıldıgı zaman,modal kapanır
    result.percent = 100;

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/process.PNG)


 
**[showPrompt :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L224)**  Kullanıcı bilgi girişi yapılan prompt modal.

    showPrompt(options: IPromptOptions): ng.IPromise<any>;

Örnek

    this.dialogs.showPrompt({ subTitle: 'Değer giriniz', initValue: 'Varsayilan değer',title:'Bilgi girişi' });

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/prompt.PNG)

*Örnek olarak edukkan [stok min limit girişi](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.controller.ts#L217) örneğine bakabilirsiniz*

**[showFileUpload :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L229)** Dosya file upload yapmak için kullanılır


    showFileUpload(options?: IFileUploadOptions): ng.IPromise<ICroppedImageUploadResult | IFileInfo>;

Örnek:

    this.dialogs.showFileUpload({ allowedExtensions: '.png,.jpeg' });

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/fileupload.PNG)

> IFileUploadOptions'ayarlarındaki [showImageCroppingArea](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L119) sadece image upload ayarları için kullanılır ve dosya seçiminden sonra clipping area paneli göstererek sadece image'in belli bir bölümünü seçmenize izin verir.Örnek için Edukkan uygulamasındaki [urunResmiEkle](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.controller.ts#L188) methodunu inceleyiniz



**[showImageCropping :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L235)** Image seçim alanını gösterir.showFileUpload ile beraber kullanılabilir.


    showImageCropping(options?: IImageCroppingOptions): ng.IPromise<ICroppedImageUploadResult>;


Örnek:

    this.dialogs.showFileUpload({ allowedExtensions: '.png' }).then((file: IFileInfo) => {
                this.dialogs.showImageCropping({ imageFile: file }).then((croppedImage: ICroppedImageUploadResult) => {
                });
            });

  

**[showModal :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L242)** Verilen parametrelere göre Modal pencere açar.

    showModal<TResult extends IBaseModel>(options: IModalOptions): ng.IPromise<TResult>;

>  Modal pencere ile ilgili ayrıntılı bilgi için BaseModalController 'i inceleyebilirsiniz

####Parametreler
options : [IModalOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L150)  Modal pencere ayarları.[Angular BootStrap Modal](http://angular-ui.github.io/bootstrap/#/modal) ayar sınıfından miras alınmıştır.


####IModalOptions

[templateUrl](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L154): Modal pencere'de açılacak olan HTML template'in relative path bilgisi.Zorunlu
[controllerUrl](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L158) : Modal pencerenin controller dosyasının fiziksel dosya relative path bilgisi.Zorunlu değil

> **Önemli** : Modal pencereyi controller kullanmadan açabiliriz.Bu durumda "[BaseModalController](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basemodalcontroller.ts)" modal'ın varsayılan controller'ı olarak set edilecektir.Bu controller'a service inject edebilmek için
> [instanceOptions.services](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L145) array property'sini kullanabilirsiniz.



[instanceOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L133) : Modal pencerenin kullanacagi parametrelerin verildiği interface.

 - model : Modal pencerenin model bilgisi
 - params : Model dışında gönderilecek ek parametreler
 - services : **Eger harici controller dosyası kullanmıyorsak**,modal pencerede kullanmak üzere,BaseModalController'a geçilecek service dizisi.


controller : Modal pencerede kullanılacak controller'in adi.Zorunlu değil.


*Return Type : Promise<> Modal pencerinin hangi tipte interface döndürecegi bilgisidir.Generic olarak TResult  belirtilir*

***
#Caching

Client cache'leme ile ilgili methodları barındıran servistir.Controller'da `this.caching` olrak erişilebilir.Eger erişilebilir değil ise "Caching" olarak inject edilebilir.

> **Önemli** : Local ve Session storagelar unavailable olması durumunda  [CookieStorage](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.service.ts#L91) kullanılmaktadir

Tüm cacheleme sınıflari [ICacher](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L4) sınıfını implemente ettiğinden aşagidaki methodlar ortakdir.

**[get :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L10)** Storage'dan verilen key bilgisine göre cache'lenen datayi döndürür

    get<TModel extends IBaseModel>(key: string): TModel;


**[store :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L16)** Verilen key bilgisine göre iligili storage'a value datasını kayit eder.

    store(key: string, value: any): void;


**[remove :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L21)** Verilen key bilgisine göre ilgili storage'dan datayi siler.

    remove(key: string): void;


###Properties

**[localStorage :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L38)** LocalStorage kullanılarak caching işlemlerini yapar

    localStorage: ICacher;


**[sessionStorage :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L42)**: SessionStorage kullanarak caching işlemlerini yapar

     sessionStorage: ICacher;


**[cookieStorage :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/caching.interface.ts#L50)** Cookie kullanarak caching işlemlerini yapar.

    cookieStorage: ICacher;


***

#Validators

Bu servis controller üzerindeki client validasyon işlemleri için kullanılır.BaseCrudController'da `this.validators` olarak erişilebilir.

> Detaylı *Validasyon* işlemleri için Validasyon sayfasını inceleyebilirsiniz.

###Properties & Methods

**[validators:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L62)** [Array] Eklenen tüm validasyon'ların listesi

    validators: IValidationItem[];


**[addValidation :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L69)** [Method] Yeni validasyon ekleme.

    addValidation(item: IValidationItem): IValidators;

####Parameters
item : [IValidationItem](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L27)  Eklenecek validasyon objesi

*Return Type : IValidators* 

**[getValidation :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L74)** [Method] Validator adına göre validasoyn bilgisini getirir.

    getValidation(name: string): IValidationItem;

**[removeValidation :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L79)** [Method] Validasyon adina göre ilgili validasyonu siler.

    removeValidation(name: string): void;

###IValidationItem 

Validasyon bilgisidir.Yapısı aşagidaki gibidir.

**[func:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L31)** [Event] Validasyon yapılacak event.TriggerOn enum bilgisine göre farkli anlarda çalışabilir.Zorunludur

     func: (args: IValidationArgs) => IP<IValidationResult> | IP<any>;

####Parameters
args : *IValidationArgs* Validasyon ile ilgili argument bilgileri
*Return Type: IValidationResult Validasyon mesajini içeren obje*

**[name :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L35)** Validasyon adı.Zorunlu değildir

    name?: string;

> **Önemli** : Eger ilgili validasyon [rtValidator](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rtvalidator) directive ile kullanılacak ise name attr zorunludur

**[enabled :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L39)** Validasyon enable/disable.Varsayilan true dur

    enabled?: boolean;


**[order :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L43)** Validasyon çalışma sırası.Varsayilan ekleme sırasıdır.Zorunlu degildir

    order?: number;

**[crudFlag :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L47)** Validasyonun controller'da hangi modlarda çalişacagi bilgisidir.Create,Update,Delete degerleri alabilir.Eger validasyon triggerOn "Action" içeriyorsa anlamlıdır.

    crudFlag?: CrudType;

**[triggerOn:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L51)** Validasyonun hangi zamanlar tetiklenecegini ifade eder.Action,Blur ve Change degerlerini alabilir.Varsayılan Action ve Blur'dur.

    triggerOn?: TriggerOn;

> **Önemli** :Blur ve Change trigger secenekleri sadece [rtValidator](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rtvalidator) ile kullanılmaktadır

###IValidationArgs 
Validasyon methoduna parametre olrak geçilir ve validasyon ile ilgili bilgileri verir.

 validator: *IValidationItem* Çalişan validasyon objesi
 modelValue?: *any* Blur veya Change triggerOn tiplerinde ilgili control icersindeki value bilgisidir
 triggeredOn: *TriggerOn* TriggerOn bilgisi

> **Önemli :** Eger validasyon Blur veya Change trigger tipinde çalişiyorsa modelValue bilgisi dolu gelicektir.Action trigger tipinde çalişiyor ise ilgili value bilglsi `this.model`üzerinden alinmalidir.
> 
> Aşagidaki şekilde model bilgisi alınabilir.
> 
>     const value = args.triggeredOn === TriggerOn.Action ? this.model.shortcut : args.modelValue;

###IValidationResult 
Validasyon method sonucunda validasyon error mesaj bilgisini implemente eden interface.

**[message :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L10)** Validasyon mesajı

    message?: string;

**[messageI18N :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L14)** Validasyon mesaji localizaed key bilgisi

     messageI18N?: string;


***

#Reporting

SSRS üzerindeki RDF raporlarını göstermeye/indirmeyi sağlayan servis."Reporting" adıyla inject edilebilir.Interface tipi [IReporting](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/reporting.interface.ts#L45) olmali

> Reporting hakkında daha fazla bilgi için [SSRS Reporting](https://github.com/BimarBilgiIslem/rota-spa/wiki/SSRS-Reporting) kısmına bakınız

###Methods

**[showReport :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/reporting.interface.ts#L51)** Parametrelerde belirtilen RDF raporunu modal ekranda açmak icin kullanılır

    showReport<TReportFilter extends IBaseReportFilter>(options: IReportViewerOptions<TReportFilter>): ng.IPromise<any>;

> Ayrıca [Dialogs](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#dialogs) servisindeki showReport methodunu inceleyebilirsiniz

####Parametreler
options: *[IReportViewerOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/reporting.interface.ts#L6)* Rapor'u modal ekranda acmak icin gerekli olan parametreler.[IDialogOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L5) interface'inden miras alir.

 - reportName: *string* RDF rapor adi
 - filter?: *TFilter* Rapor filtresi

**[downloadReport:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/reporting.interface.ts#L56)** Parametrelerde belirtilen rdf raporunu download etmek icin kullanılır.


    downloadReport<TReportFilter extends IBaseReportFilter>(options: IReportDownloadOptions<TReportFilter>): ng.IPromise<any>;

####Parametreler
options : *[IReportDownloadOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/reporting.interface.ts#L19)* Rapor download yapılabilmesi için gerekli olan ayarlar.

 - reportName: *string* RDF rapor adi
 - displayReportName: *string* İndirilen dosya'nın user-friendly adi.
 - filter?: *TFilter* Rapor filtresi
 - reportExportType?: *ReportExportTypes* Raporun hangi formatta download edilecegi bilgisidir,`None, Excel, Pdf, Html, Word, Excelopenxml`degerlerini alabilir.Varsyailan Pdf'dir
 - reportDispositonType?: *ReportDispositonTypes* Raporun Inline, Attachment şeklinde açalicagi bilgisi.Varsayilan Attachment'tir.



Örnek

Raporu EXCEL olarak download 

     this.reporting.downloadReport({
                reportName: "TeklifListesi",
                displayReportName: this.localization.getLocal('rapor.teklifListesixls'),
                filter: this.reportFilter,
                reportExportType: ReportExportTypes.Excel,
            });

Raporu PDF olarak inline açma

       this.reporting.downloadReport({
            reportName: "TeklifListesi",
            displayReportName: this.localization.getLocal('rapor.teklifListesixls'),
            filter: this.reportFilter,
            reportDispositonType:ReportDispositonTypes.Inline
        });


***

#Localization

Bu servis localization ile ilgili işlemleri yapmak için kullanılan servistir.Contoller üzerinde `this.localization` şeklinde erişilebilir.

> Localization ile ayrıntılı bilgi için Localization sayfasına bakabilirsiniz

###Properties & Methods

**[currentLanguage:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/localization.interface.ts#L28)** [obj] Aktif dil bilgisi ile ilgili bilgileri verir

    currentLanguage: ILanguage;

**[getLocal:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/localization.interface.ts#L35)** [Method] Verilen key bilgisine göre aktif dil karşılığını verir

    getLocal(key: string): string;


**[getLocal:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/localization.interface.ts#L43)** [Method] Verilen key bilgisine göre aktif dil karşılığını format'lı olarak verir

    getLocal(key: string, ...params: string[]): string;

Örnek:

	//rota.confirmdeleteitem = 'Are you sure to delete {0} ?'
    this.localization.getLocal('rota.confirmdeleteitem','Acme Company');


**[getLocal :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/localization.interface.ts#L51)** Verilen key bilgsine göre aktif dil karşışığını local context'e (scope) göre parse ederek verir.

     getLocal(key: string, scope: any): string;

Örnek:

    //rota.confirmdeleteitem = 'Are you sure to delete {{message}} ?'
    getLocal('rota.confirmdeleteitem',{message:'Acme Company'});


***

#SignalR

Anlık veri transferi için kullanılan Hub obje'sidir.Server tarafindaki Hub'lar ile birlikte çalışır.

Öncelikle Hub sınıfını kullanacagimiz Controller/Api'te import etmemiz gerekiyor

    import {Hub} from "rota/services/signalr.hub";
    
Controller member olarak Hub objemizi tanımlıyoruz

    menuHub: IHub<IMenuHubServerMethods, IMenuHubServerMethods>;

Artık Hub objemizi create edebiliriz.

	this.hub = new Hub("[server hub adi]",[options]);

###Properties & Methods

**[constructor:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/signalr.hub.ts#L49)**  Yeni bir Hub sınıfı yaratır


    constructor(hubName: string, private options: IHubOptions<TListeners>)

####Parametreler

 - hubName: *string* Server tarafta konuşagi HUB adı.Zorunlu
 - options :*IHubOptions<TListeners>* Server communication ile ilgili options bilgileri.Zorunlu degil.

**[listeners :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/signalr.interface.ts#L16)** Client tarafta server tarafindan tetiklenecek listener method interface'i

     listeners?: TListeners;

**[methods:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/signalr.interface.ts#L21)** Server tarafta call edilecek method name bilgisi
   

     methods?: Array<string>;

Örnek

**Client**

*Ortak bir sınıf methodu* 

    interface IMenuHubServerMethods {
        menuEklendi: (model: IMenu) => void;
	}

*Server tarafin call edeceği client listener methodu tanımlıyoruz*

    this.menuHub = new Hub<IMenuHubServerMethods, IMenuHubServerMethods>("menuHub",
                {
                    methods: ["menuEklendi"]
                });
*Crud controller'da model kayit edildikten sonra server tarafta menuEklendi mehtodu call ediliyor*

    afterSaveModel(options: ISaveOptions): void {
            if (options.isNew) {
                this.menuHub.methods.menuEklendi(this.model.toJson());
            }
        }

  *Dinleyen sayfa konfigurasyonu da aşagidaki şekilde.menuEklendi methodu çagirilince gelen datayi listeye ekliyor.*
  
     this.menuHub = new Hub<IMenuHubServerMethods, IMenuHubServerMethods>("menuHub",
                {
                    listeners: {
                        menuEklendi: menu => {
                            this.$scope.$apply(() => {
                                this.gridData.unshift(menu);
                                this.logger.toastr.info({ message: 'Yeni menu eklendi' });
                            });
                        }
                    }
                });

**Server**

    [HubName("menuHub")]
        public class MenuHub : Hub
        {
            public void MenuEklendi(MenuCrudDtoModel model)
            {
                Clients.Others.menuEklendi(model);
            }
        }


***
#Common

Bu servis sık kullanılan utility fonksiyonlarını içeren helper servisidir.`this.common` olarak Controller/Api lerden erişilebilir.Sık kullanılan methodlar aşagidaki gibidir.

##Methods

**[isNullOrEmpty :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L257)** Verilen value string bilgisinin null/undefined veya boş string olma durumunu kontrol eder

    isNullOrEmpty(value: string): boolean;

**[isAssigned :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L262)** Verilen objenin truty/falsy durumunu kontrol eder.

    isAssigned(value: any): boolean;

**[isNotEmptyObject:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L163)** Verilen value değerinin boş veya falsy object ({}) olma durumunu kontrol eder.

    isNotEmptyObject(value: any): boolean;

**[promise :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L180)** Resolved Promise döndürür.Istenirse generic tip belirtilebilir.

    promise<T>(p?: T): ng.IPromise<T>;

Örnek:

    this.common.promise<IUser>({userName:"sercan.gurbuz"});

**[rejectedPromise :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L185)** Rejected Promise döndürür..Istenirse generic tip belirtilebilir.

    rejectedPromise<T>(reason?: T): ng.IPromise<T>;
Örnek :

    this.common.rejectedPromise<IValidationResult>({message:"Hatalı giriş.!"});

 **[newCrudModel :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L235)**Yeni crud model bilgisi yaratır.
 
     newCrudModel<TModel extends IBaseCrudModel>(...props: any[]): TModel;

Örnek:

	const userModel = this.common.newCrudModel<IUser>({name:"sercan"});
	//userModel bilgisi
	{
		id:0,
		name:"sercan",
		modelState : 1//ModelState.Detached
	}

**[extend:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L246)** Verilen source objesini,extensions parametreleri ile extend eder.

    extend<TSource>(source: TSource, ...extensions: any[]): TSource;


###Guard Methodlar

**[isString :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L267)** Verilen parametrenin String olma durumuna göre boolean döndürür

    isString(value: any): value is string;

**[isArray :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L272)**Verilen parametrenin Array olma durumuna göre boolean döndürür

    isArray<T>(value: any): value is Array<T>;


**[isFunction :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L277)** Verilen parametrenin Function olma durumuna göre boolean döndürür

    isFunction(value: any): value is Function;


**[isDefined :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L282)** Verilen parametrenin Undefined olma durumuna göre boolean döndürür
   

    isDefined<T>(value: any): value is T;

**[getRandomNumber :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L306)** Unique bir değer döndürür

    getRandomNumber(): string;

***
