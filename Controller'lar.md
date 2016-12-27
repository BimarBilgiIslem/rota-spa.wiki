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
#BaseModelController

> **Önemli** : BaseModelController miras almak yerine,bu controllari miras alan diğer controller'lar kullanılmalıdır (BaseCrudController,BaseListController...)

Model ile ilgili  base implementasyonları sağlayan abstract controller'dir.BaseController'dan miras alir.Asenkron model çagirimi,model erişimi,error yönetimi vs. gibi işlemlerden sorunludur.Tanımlama yaparken generic model tipini belirtmemiz gerekmektedir.Model `IBaseCrudModel`'i extend etmesi gerekiyor.
   

    class BaseModelController<TModel extends IBaseCrudModel> extends BaseController


Aşagidaki sistem builtin servisleri inject olmaktadir

 - $q: ng.IQService;
 -  $http: ng.IHttpService;

###Methods

**[getModel :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basemodelcontroller.ts#L45)** Temel model fetch methodu.Bu method model bilgisini set etmek için kullanılır.

> Miras alan controllerde otomatik olarak veya konfigurasyona göre bu method çagirilmaktadir.Direk çağırım **olmamalıdır**

    abstract getModel(modelFilter?: IBaseModelFilter): ng.IPromise<TModel> | TModel | ng.IPromise<IBaseListModel<TModel>> |
            IBaseListModel<TModel> | ng.IPromise<IPagingListModel<TModel>> | IPagingListModel<TModel>;

####Parametreler
modelFilter: *IBaseModelFilter* Model bilgisini cekmek icin gerekli olan filtre bilgisidir.Örnegin,BaseCrudController'de ilgili kaydın filtresi {id: 5} şeklinde olabilir.Listeleme sayfalarında ise filtre kriterleridir.

*Return Type : Override eden Controller tipine göre Literal Object,Array veya Promise olabilir.Promise datası Object veya Array olmali*

**[loadedModel :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basemodelcontroller.ts#L51)** Model yüklendikten sonra çalışan method.

    loadedModel(model: TModel | IBaseListModel<TModel> | IPagingListModel<TModel>): void


> **Önemli**: loadedModel eger override edilecekse,base loadedModel call edilmeli.
> 
>     super.loadedModel(model);

####Parametreler
model : *TModel | IBaseListModel<TModel> | IPagingListModel<TModel>* Model yüklendikten sonra,controller tipine göre single model,liste model veya paging list model döndürür



***
