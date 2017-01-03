#Api'ler nasıl kullanılır
Aşagidaki adımları kullanarak api'leri controller'a inject edebilirsiniz.

Öncelikle kullanacaginiz api fiziksel dosyasını yüklemeniz gerekiyor.Api'yi kullanacaginiz controller ve api içerisinden aşagidaki gibi yüklüyoruz

urun.controller dosyasi path = `/app/admin/urun/urun.controller.js` 
urun.api.js dosyasi path  = `/app/admin/urun/urun.api.js`


//urun.controller.js 

    import "./urun.api"

şeklinde api dosyasını yüklüyoruz.

> **Not** : Js dosyalarıni  relative veya absolute olarak yükleyebilirsiniz.Bu örnekte controller ile api aynı folder'da oldugunda `./` şeklinde relative parametresi ile kullanılmıştır.Absolute kullanmak isterseniz `admin/urun/urun.api` şeklinde yükleyebilirsiniz.

2 . adım olarak ilgili api'yi controller'a inject etmemiz gerekiyor.Controller adından sonraki parametreler,inject olucak dependecy'lerdir.Buraya istedigimiz kadar api inject edebiliriz.

    App.addController("urunController", UrunController, "urunApi");

3 . adım olarak ilgili api'nin temsil edilecegi controller member değişkenini tanımlamamiz gerekiyor.

	urunApi: IUrunApi;

> **Önemli :** Controller member değişkenini tanımlarken camelCase kullanmalısınız.
> 
>     currentUser : IUser;
>     App.addController("urunController", UrunController, "CurrentUser");

  
> edukkan uygulamasındaki [urun.controller](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.controller.ts) dosyasina api ekleme ile ilgili göz atabilirsiniz.

	

#BaseApi

Api'ler genel olarak restful service'ler ile iletişim ve bussiness methodlar için kullanılan angular servisleridir.Fayda'sı Controller'ları kirletmemiş ve seperation of concern ilkesine uymuş oluruz.

Api'lerin base sınıfı `BaseApi`'dir.Bu api nin görevi,request url'leri ayarlamak ve request methodları bazında kısayollar sağlamaktır.Ayrıca `fileupload` işlemi'de bu `api` icerisinde sağlanmaktadir

Aşagidaki sistem servis'leri inject edilir

 - $q: angular.IQService;
 - $http: ng.IHttpService;
 - uploader: ng.angularFileUpload.IUploadService;

> **Not :** Belirtmekte fayda var,angular servisleri singleton nesnelerdir.App lifetime boyunca sadece 1 kere yaratılırlar

###Constructor

     constructor(bundle: IBundle, public controller?: string, private moduleId?: string)

####Parametreler
**bundle** : *IBundle* BuiltIn servisler'i barındıran bundle objesidir

**controller** : *string* Server tarafta varsayilan hangi controller ile çalişacaksa onun adi verilmelidir.Zorunlu değildir.

**moduleId** : *string* Bu Api cross origin şeklinde kullanılıyorsa moduleId zorunludur.`xDomPath`'de verilen domain key bilgisidir.Oluşacak sorguların absolute oluşmasını sağlar.Detaylı bilgiyi [Cross Origin](https://github.com/BimarBilgiIslem/rota-spa/wiki/Cross-origin-%C3%A7al%C4%B1%C5%9Fma) sayfasından alabilirsiniz

###Properties
    
 **[caching :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecrudcontroller.ts#L65)** [Caching](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#caching) servisi

     caching: ICaching;


**[logger:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L64)** [Logger](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#logger) Servisi

    logger: ILogger;


**[config :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L76)** App global config bilgilerinin bulunduğu sınıf.

    config: IMainConfig;

**[constants :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L56)** Uygulama genelindeki global constants objesi

    constants: IConstants

**[localization :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/basecontroller.ts#L84)** [Localization](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#localization) servisi


    localization: ILocalization;



###Methods
**fileUpload :** Dosya upload etmek için kullanılan method.

    fileUpload(file: IFileInfo, params?: any): ng.IPromise<IFileUploadResponseData> 

####Parametreler
file : *IFileInfo* Kullanıcı tarafından seçilen,server'a gönderilecek olan dosyanın bilgilerini barindiran obj.

params : *any* Dosya stream ile birlikte server'a gönderilecek param bilgileri.

Return Type : `Promise<IFileUploadResponseData>`  Server cache guid id bilgisi


> **ÖNEMLİ** :  FileUpload şu şekilde çalışmaktadir.Dosya server'a gonderilip server'da cache'lenir.Cache key sonuc olarak client'a  döner.(`newUid`) .Modelin kayıt işlemi sırasında bu cache key ile birlikte server'a gönderilir.Server'da ilgili methodlar yardımıyla dosya key ile cache'den okunur ve ilgili yerlere kayit edilir.
> 
> NOT : Bu method server tarafinda [constants'da belirtilen endpoint](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/constants.ts#L31) url'sini call eder. (FileUpload)

**get :** Get methodunu kullanarak restful service sorgusu ceker.3 farkli overload methodu vardir.

    get<T extends IBaseModel>(options: IRequestOptions): ng.IPromise<T>;
    get<T extends IBaseModel>(action: string, params?: any): ng.IPromise<T>;
    get<T extends IBaseModel>(action: string, params?: any, cache?: boolean): ng.IPromise<T>;

####Parametreler
options: *IRequestOptions* Aşagida detayli aciklanmiştir.

action : *string* Server tarafta call edecegi action adıdır.

	this.get("kasaBilgileri");
params : *any* Get sorgusu için verilen querystring param bilgisi

	this.get("kasaBilgileri",{foo:"dummyParam"});

cache : *boolean* Eger true verilirse,Get sorgusu sonucu cache'lenir.Cache key URL + params/payload bilgisidir.


**post :** Post methodunu kullanarak restful service sorgusu ceker.3 farkli overload methodu vardır

    post<T extends IBaseModel>(options: IRequestOptions): ng.IPromise<T>;
    post<T extends {}>(action: string, data?: any): ng.IPromise<T>;
    post<T extends {}>(action: string, data?: any, cache?: boolean): ng.IPromise<T>;

####Parametreler
options: *IRequestOptions* Aşagida detayli aciklanmiştir.

action : *string* Server tarafta call edecegi action adıdır	

data: *any* Post sorgusu için verilen payload bilgisi

	this.post("kullaniciKaydet",{userName:"sercna.gurbuz"});

cache : *boolean* Eger true verilirse,Post sorgusu sonucu cache'lenir.Cache key URL + params/payload bilgisidir.



##IRequestOptions

**url :** Sorgunun server hangi URL'yi call edecegi bilgisi

    url?: string;

**params :** GET methodu querystring bilgisi

    params?: any;

**data:** POST methodu payload bilgisi

    data?: any;

**controller :** Constructor'da tanımlanan varsayılan controller 'dan farkli bir controller'a sorgu cekmek istiyorsak bu property'i kullanilir.

     controller?: string;

**action :** Server tarafta call edecegi action adıdır.

    action?: string;

**cache :** Eger true verilirse,Post sorgusu sonucu cache'lenir.
  
    cache?: boolean;

 **cacheType :** Cache storage bilgisi.`LocalStorage,SessionStorage,CacheStorage,CookieStorage` bilgilerini alabilir

    cacheType?: CacherType;

**cacheKey :** Cache key.Eger tanımlanmaz ise URL + params/payload şeklinde set edilecektir
  
    cacheKey?: string;
 
**showSpinner :** Bu flag false set edilirse,sorgu esnasında ajax spinner gösterilmez.Varsayılan true

    showSpinner?: boolean;

***
#BaseCrudApi

Bu Api temel CRUD restful service cagirimlerinin kısayol methodlarını içerir.Bu methodlar ve cagirdigi varsayılan restful service action adları aşagidaki tablodaki gibidir.

| Method       	| Action Adı      	|
|--------------	|-----------------	|
| getList      	| getlist         	|
| getPagedList 	| getpagedlist    	|
| getById      	| getmodelbyid    	|
| save         	| savechanges     	|
| delete       	| deletemodelbyid 	|


> NOT : Bu server action adlarını `config.crudActionNames` ayarından override edebilirsiniz.

Class tanımında api'nin çalışacagi model interface (`TModel`) bilgisini geçmeliyiz.

    class BaseCrudApi<TModel extends IBaseCrudModel> extends BaseApi


###Methods

**getList :** Verilen filter bilgisine göre `GET` requesti ile sorgu çeker.Sonucta Array olmasi beklenir.

    getList(filter?: IBaseModelFilter, controller?: string): ng.IPromise<TModel[]>

####Parametreler
filter : *IBaseModelFilter* `GET` sorgusunun params bilgisi

controller : *string* Varsayılan controller sışında farkli bir controller kullanılmak isteniyorsa bu parametre kullanılmalı

*Return Type : Promise Array*

**getPagedList :** Verilen filter bilgisine göre `GET` requesti ile sorgu çeker.Sonucta paged data ve toplam satir sayisi bilgilerinin gelmesi beklenir.

    getPagedList(filter?: IBaseModelFilter, controller?: string): ng.IPromise<IPagingListModel<TModel>> 

> Not : filter bilgisinin pageIndex ve pageSize bilgilerini icermesi gerekiyor.Bu isimler [constants](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/config/constants.ts#L84) dosyasında tanımlanmıştır

####Parametreler    
filter : *IBaseModelFilter* `GET` sorgusunun params bilgisi

controller : *string* Varsayılan controller sışında farkli bir controller kullanılmak isteniyorsa bu parametre kullanılmalı

*Return Type : Promise Array*


**getById :** Verilen Id parametresine göre `GET` sorgusu çeker.

    getById(id: number, controller?: string): ng.IPromise<TModel>

####Parametreler    
id: *number* `GET` sorgusunun params id bilgisi

controller : *string* Varsayılan controller sışında farkli bir controller kullanılmak isteniyorsa bu parametre kullanılmalı

*Return Type : Promise Model*


**save :** Model Save işlemi için POST sorgusu cekmek için kullanılır

    save(model: TModel, controller?: string): ng.IPromise<ICrudServerResponseData> 

####Parametreler    
model: *TModel* `POST` sorgusunun payload bilgisi

controller : *string* Varsayılan controller sışında farkli bir controller kullanılmak isteniyorsa bu parametre kullanılmalı

*Return Type : Promise ICrudServerResponseData*

> ICrudServerResponseData ile ilgili detayli bilgiyi [buradan](https://github.com/BimarBilgiIslem/rota-spa/wiki/Controller%27lar#icrudserverresponsedata) bulabilirsiniz

**delete :** Model silme işlemini yapmak icin verilen id parametresiyle POST sorgusu oluşturur.

     delete(id: number, controller?: string): ng.IPromise<any>

####Parametreler    
id: *number* `POST` sorgusunun id payload bilgisi

controller : *string* Varsayılan controller sışında farkli bir controller kullanılmak isteniyorsa bu parametre kullanılmalı

*Return Type : Promise*