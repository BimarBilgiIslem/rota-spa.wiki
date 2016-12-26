#BaseController

[BaseController](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts) Tüm controller'in miras aldığı,temel form ve service injection implementasyonlarını içeren abstract controller sınıfıdır.

Aşagidaki sistem builtin servisleride inject olmaktadir

 - $rootScope: IRotaRootScope;
 - $scope: ng.IScope;
 - $window: ng.IWindowService;
 - $stateParams: ng.ui.IStateParamsService;
 - $document: duScroll.IDocumentService;
 - hotkeys: ng.hotkeys.HotkeysProvider;

###Properties

**[logger:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L64)** [Logger](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#logger) Servisi

    logger: ILogger;

[notification :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L15) [Notification](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#notification) logger servisidir

    notification: IBaseLogger


[toastr:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L15) [Toastr](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#toastr) logger servisidir

    toastr: IBaseLogger


[console:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L15) [Console](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#console) logger servisidir

    console: IBaseLogger

**[dialogs :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L72)** [Dialog](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#dialogs) servisi

    dialogs: IDialogs;

**[config :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L76)** App global config bilgilerinin bulunduğu sınıf.

    config: IMainConfig;

**[constants :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L56)** Uygulama genelindeki global constants objesi

    constants: IConstants

**[routing:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L80)** [Routing](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#routing) sınıfı
   

     routing: IRouting;

**[localization :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L84)** [Localization](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#localization) servisi


    localization: ILocalization;

**[rtForm :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L226)** [rtForm](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rtform) directive'nin scope üzerindeki form controller'i.

    rtForm: ng.IFormController


> `isFormDirty,isFormValid,isFormInvalid,isFormPristine,isFormPending` eventleri rtForm controller bilgisine göre uygun validasyon verisini döndürmektedir.

###Methods

**[isAssigned :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L170)** Verilen value parametresine göre truety/falsy kontrolu yapar

     isAssigned(value: any): boolean ;

**[on :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L178)** Mesaj listener eventini register eder.

    on(eventName: string, fn: (...args: any[]) => void): void 


**[broadcast:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L187)** Event broadcast eder.Register edilen eventler,scope destroy oldugunda,onlarda temizlenir.

     broadcast(eventName: string, ...params: any[]): void




***
