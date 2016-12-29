
#ObserableModel

Model property tracking ve model state değişimlerini takip etmek amacıyla literal object model,recursive olarak Obserable model'e çevrilir.Nested list modeller `IBaseListModel<TModel>` tipinde olmalıdır.

Convert işlemi,[BaseCrudController](https://github.com/BimarBilgiIslem/rota-spa/wiki/Controller%27lar#basecrudcontroller) ve [BaseModalController'da](https://github.com/BimarBilgiIslem/rota-spa/wiki/Controller%27lar#basemodalcontroller) server'dan JSON olarak gelen veya literal object olarak geçilen model parametresi `BaseModelController.setModel()`methodunda `ObserableModel`'e çevrilir.

ObserableModel sınıfı `IObserableModel`'i implemente eder.Bu interface'de `IBaseCrudModel`den miras almaktadir.

`id,modelState,isActive` property'leri IBaseCrudModel'den gelmektedir.

####Constructor

Parametre olarak takip edilecek literal object verilir

    constructor(initialValues?: any) 

Örnek :

    import { ObserableModel } from "rota/base/obserablemodel";
    const obj = {userName:"sercan.gurbuz"};
    const oModel = new ObserableModel(obj);

####Properties

**id:** Modelin unique id parametresi (PK)

    id:number

**modelState :** Modelin state parametresidir.`Detached,Unchanged,Added,Modified,Deleted` degerleri alabilir.

    modelState:ModelState

>Not :  Bu state EntityFramework'teki [EntityState](https://msdn.microsoft.com/en-us/library/system.data.entity.entitystate%28v=vs.113%29.aspx) ile aynı mantıkta çalışmaktadır

**_readonly :** Eger true verilirse model sadece okunabilir şeklinde set edilir.

    _readonly?: boolean;

**_orginalValues :** Literal object olarak verilen modelin orjinal hali.

    _orginalValues?: IDictionary<any>;

**_values:** Literal object olarak verilen modelin guncel value bilgileri

     _values?: IDictionary<any>;

####Methods

**revertOriginal :**  Yapılan tüm değişiklikler geri alinir.

     revertOriginal?: () => void;

**remove :** `modelState` bilgisi eger `modelState` `unChanged` ise `Deleted`'e değilse `Detached`'e çekilir

    remove?: () => void;

**extendModel :** Modeli parametrede verilen source objesi ile extend eder.

    extendModel?: (source: TModel) => void;

**cloneModel :** Bu method modeli *orjinal hali* ile kopyalar

    cloneModel?: () => TModel;

**acceptChanges :** Yapılan tüm değişiklikleri orjinalValues'a set eder ve 

    acceptChanges?: () => void;  

**toJson :** Bu method obserable model'i literal object'e çevirir.`onlyChanges` parametresi sadece değişiklik yapılan property'leri literel object olarak set eder.

      toJson?: (onlyChanges?: boolean) => TModel;   

> Not : Crud sayfalarda restful servise ilgili obserable model gönderilirken `model.toJson()`methodu kullanılmalıdır.`saveModel` method'undaki options (`ISaveOptions`) parametresi 'den gelen `jsonModel`'de ynı şekilde kullanılabilir.

**subscribeDataChanged :** Model değişikliklerinden haberdar olmak için bu register methodu kullanilabilir.

    subscribeDataChanged?: (callback: IModelDataChangedEvent) => void;
    
Örnek :

	this.model.subscribeDataChanged((action?: ModelStates, value?: any, oldValue?: any, key?: string) => {
                //...do fancy things
            });

##IBaseListModel

Convert işleminde eger literal object'e ait nested `array` var ise bu array'lar `IBaseListModel<TModel>` tipinde set edilir.Standart `array` özelliklerine ek olarak aşagidaki [extension methodlar](https://github.com/BimarBilgiIslem/rota-spa/blob/f38a02fbbc33d3ba17634396d6797973a22e2d55/RotaTsFrameworkDemo/app/rota/extensions/listmodel.extensions.ts) kullanilabilir.

####Properties

**_readonly :** Listeye ekleme ve cikarma işlemlerini (Ayrıca tüm model değişiklikleri) engellemek istiyorsak bu property'i true set edebiliriz.

     _readonly?: boolean;

####Methods

**subscribeCollectionChanged :** Liste değişimlerini takip etmek amaciyla kullanılır.Model Ekleme/Cikarma işlemlerinde tetiklenir.

     subscribeCollectionChanged?: (callback: IModelCollectionChangedEvent) => void;

> Not : ModelState'e göre bu method tetiklenir.Remove ve Added state bilgileri bu eventi tetikler

**revertOriginal :** Yapılan tüm değişiklikleri geri alır

    revertOriginal?: () => void;


**findById :** Unique id ye göre listede arama yapar.

    findById?: (id: number) => TModel & IObserableModel<TModel>;


**where :** Verilen prefetch'e uyan tüm kayıtları döndürür

    where?: (fn: _.ListIterator<TModel, boolean>) => IBaseListModel<TModel>;

Örnek 

    this.model.filesModels.where(a => a.name === "test");

**firstOrDefault :** Verilen prefetch'e uyan ilk kaydı veya undefined döndürür

    firstOrDefault?: (fn?: _.ListIterator<TModel, boolean>) => TModel & IObserableModel<TModel>;

**any :** Verilen prefetch'e uyan herhangi bir kayit varsa true döndürür

    any?: (fn: _.ListIterator<TModel, boolean>) => boolean;

**count :** Verilen prefetch'e uyan kayıt sayısını döndürür

      count?: (fn: _.ListIterator<TModel, boolean>) => number;

 
 **remove :** Listeden ilgili item'i `Deleted` olarak işaretler

     remove?: (item: TModel) => IBaseListModel<TModel>;

**removeById :** id'si verilen modeli `Deleted` olarak işaretler

    removeById?: (id: number) => IBaseListModel<TModel>;

  **deleteById :** id'si verilen modeli siler

      deleteById?: (id: number) => IBaseListModel<TModel>;

**removeAll :** Tüm modelleri`Deleted` olarak işaretler

    removeAll?: () => IBaseListModel<TModel>; 

**add :** Listeye yeni model ekler

    add?: (item: TModel | IObserableModel<TModel>) => IBaseListModel<TModel>;

> **Önemli :** Array standart ekleme methodlari (`unshift,push`) yerine bu method kullanılmalı

   
**new :**   Yeni bir model yaratir.

    new?: (values?: IBaseCrudModel) => TModel;  

 **sum :** Prefecth methodunda verilen şarta uyan property'leri toplamini verir

     sum?: (fn: _.ListIterator<TModel, number>) => number;

Örnek :
Anlamsız bir örnek ama yinede konuyu demonstrate ediyor.`Id` toplamlarını verir 
	
    this.model.filesModels.sum(a => a.id);
    
#ModelState

ModelState,modellerin CRUD state bilgisidir.Bu bilgi ile modelin,yaratılıcagi,guncellencegi,silenecegi veya herhangi bir işlem yapılmayacagi gibi bilgiler set edilir.Yeni model yaratıldıgında `modelState` bilgisi `Detached` olarak set edilir.


> **ÖNEMLİ** : CRUD sayfalarda `Detached` modeller `toJson()` methodunda elimine edilir ve server'a gönderilmez !

Örnegin
`modelState` bilgisi

Yeni kayıt eklenecek ise  `Added` 
	Güncellenecek ise  `Modified` 
	Silinecek ise `Deleted`
	Herhangi bir işlem yapılmayacaksa `UnChanged` olmalıdır.

> **ÖNEMLİ :** Property'i kullanıcı tarafindan veya programatik olarak değiştirildiginde bağlı oldugu model'in modelState bilgisi `Modified` 'a set edilir (Eger mevcut state'i `Unchanged` ise)
> 
> **ÖNEMLİ** : Eger `IBaseListModel<T>` tipindeki bir nested listeye `add` methodu ile item eklersek ,eklenen modelin `modelState` bilgisi otomatik `Added`'a cekilir.(Eger mevcut state 'i `Detached` ise)

**CRUD işlemlerinde silme,güncelleme gibi işlemler anlık olarak değil,tek bir request'te modelState'ler ile yapılmalıdır.**