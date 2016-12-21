
#rtSelect
 Dropdown componenti. Combobox ve autocomplete olarak 2 farkli modda çalişir

####Combobox

    <rt-select ng-model="vm.model.kategoriId" on-fetch="vm.kategoriApi.listeyiAl()" value-prop="id" display-prop="kategoriAdi"></rt-select>

Directive yüklenirken **on-fetch** eventi çalışır ve event sonucunda dönen array veya promise,rt-select'e bind edilir.**value-prop** seçilen item'ın value property'sini **display-prop**'da ekranda basılacak olan property'nin adının içerir

####AutoComplete

    <rt-select ng-model="vm.model.kategoriId" on-refresh="vm.kategoriApi.listeyiAl(keyword)" on-get="vm.kategoriApi.kategoriGetir(id)" value-prop="id" display-prop="kategoriAdi"></rt-select>

rt-select directive'inde girilen text (keyword) bilgisinin length değeri eğer 3 den ([minAutoSuggestCharLen](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L47)) fazla ise **on-refresh** eventi her keypress'de çalişarak event sonucunda dönen array veya promise'i rt-select'e bind eder.Aynı şekilde **value-prop** seçilen item'ın value property'sini **display-prop**'da ekranda basılacak olan property'nin adının içerir


----------


####Combobox Binding

**[on-fetch](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L254) :**  *[Event]* Combobox modda sayfa açilirken (directive yüklenirken) çalışır ve dönen array / promise datası rt-select'in datasi olarak bind edilir.Eventi controller üzerinde veya api üzerinde tanımlayabilirsiniz.Edukkan örnegindeki kategorileri çeken [on-fetch methodu](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/kategori/kategori.api.ts#L15)

    onFetch: IItemsDataSourceMethod<Array<ISelectModel>>;

####Parametreler
params: [Object]  rtSelect üzerine tanımlanmış olan params attr'ü evente parametre olarak geçilir.(Opsiyonel)

*Return Type: Array veya Promise olabilir.Promise datasi array olmali*

**[items :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L250)** *[Attr]* Eğer rt-select datası dinamik olarak yükenecekse bu attribute kullanılır.items her zaman **array** olmalıdır.Edukkan örneginde alt kategorileri dolduran [örneğe](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.controller.ts#L202)  bakabilirsiniz

    items: ISelectModel[];

*Type : Array*
####AutoComplete Binding

**[on-refresh:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L258)** *[Event]* on-refresh eventi girilen text bilgisine göre tetiklenir ve event sonucu dönen array veya promise bilgisi rt-select'e bind edilir.Burda önemli nokta min 3 karakter (default) girildikten sonra on-refresh methodu tetiklenir.Constants te tanımlı olan bu deger ([minAutoSuggestCharLen](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L47)) aynı isimli minAutoSuggestCharLen attribute'u ile override edilebilir.

    onRefresh: IItemsDataSourceMethod<Array<ISelectModel>>;

#####Parametreler
*keyword:*Girilen text bilgisi

*Return Type: Array veya Promise olabilir.Promise datasi array olmali*

**[on-get:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L262)** *[Event]* Bu event ngModel'de "id" si belirtilen item'in text bilgisini çekmek için kullanılır.Genellikle "edit modda" acilan sayfalarda model üzerindeki Id ye göre event tetiklenir ve dönen model rt-select'e bind edilir.

    onGet: IItemsDataSourceMethod<ISelectModel>;

#####Parametreler
*id:* Model üzerindeki id bilgisi

*Return Type : Object olmalı*

> **NOT**: on-get eventi *ComboBox* modda da çalışabilir.Eğer "id" si verilen model bilgisi rt-select items içinde bulanamaz ise ve on-get eventi tanımlı ise,on-get eventi çalışatırılarak ilgili id'li item çekmeye çalışılır.


----------


####Diğer Attributes ve eventler

**[onChange:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L233)** [Event] rt-select model value bilgisi değiştiğinde bu event tetiklenir.Default olrak sadece user intervention oldugunda çalişir fakat programatik olarak çalışması istenirse [fireOnchange](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L142) attr kullanılması gerekmektedir.

#####Parametreler
args: [ISelectedEventArgs](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L68) 

*Return Type:Void*


**[displayTemplate:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L104)** [Attr] Eger custom display text oluşturulmak isteniyorsa,bu attr kullanılanılabilir.Tanımladığımız makro'ların model üzerinde bulunması gerekmektedir.Makro lari tanımlarken double süslü parantez içibe tanımlıyoruz.

Aşagidaki örnekte ülke bayrağı ile beraber ülke adı listelenmektedir.

     <rt-select ng-model="vm.filter.bayrakUlkeLokasyonId"
                                   on-refresh="vm.lokasyonApi.getUlkelerByAd(keyword)"
                                   on-get="vm.lokasyonApi.getById(id)"
                                   value-prop="id"
                                   display-template="<i class='famfamfam-flag-{{ulkeKod}}'></i> {{lokasyonAd}}">

</rt-select>

     displayTemplate: string;

> **NOT**: Combobox modda displayTemplate tanımladıysanız customFilter tanımlamak zorundasınız !

**[customFilter:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L114)** [Attr] Bu attr **Combobox mod** için, search input'a girilen keyword'ün hangi property'e göre arama yapacağını belirtir.Comma ile birden fazla alan belirtebilirsiniz.

**[selectedTemplate:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L108)** [Attr] DisplayTemplate attr gibi fakat sadece seçilmiş olan item a bu template'i uygular

    selectedTemplate: string;

**[minAutoSuggestCharLen:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L134)** [Attr] AutoComplete modda minimum girilecek olan keyword bilgisinin uzunluğu'dur.

    minAutoSuggestCharLen: number;

**[fireOnchange:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L142)** Herhangi bir value atanmadan kullanılır.Eger rt-select üzerine bu attr tanımlanırsa,programatik olarak yapılan value değişimlerinde de on-select eventi çalıştırılır.

    fireOnchange?: boolean;

**[groupbyProp:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L96)** [Attr] Verilen attr değerine göre display text bilgilerini gruplayarak ekrana getirir


    <rt-select ng-model="vm.model.userId"
                                   items="vm.bkgService.users"                                 
                                   value-prop="id"
                                   selected-template="<span class='badge'>{{ad}} {{soyad}}</span>"
                                   display-template="{{ad}} {{soyad}}"
                                   groupby-prop="category"
                                   custom-filter="ad,soyad"></rt-select>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/groupby.PNG)

    groupbyProp: string;

**[onRetrived :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L238)** [Event] Bu event rt-select  datasi bind oldugu anda çalişir.

####Parametreler
items: [Array] Bind olunan rt-select datasi


    onRetrived: (model: { items: Array<ISelectModel> }) => void;

*Return Type:Void*


**[newItemOptions:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L146)** [Attr] Bu attr [modal options](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L150) tipindedir ve tanımlandıgında rt-select yanında (+) butonu gösterir.Bu button modal options ta tanımlı olan bilgilere göre pencere acar ve modal sonucu olarak dönen model bilgisini rt-select'e bind eder ve seçer.



![enter image description here](https://dl.dropboxusercontent.com/u/31471810/newitem.PNG)

    newItemOptions: IModalOptions;


**[onStyle:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L156)** [Event] Bu event rt-select item'larını style bilgisi'ni döndürü ve her item için ayrı ayrı çalıştırılır.

    <rt-select on-fetch="vm.bkgService.getBkgDurumlari()"
                                   ng-model="vm.model.bkgDurumu"
                                   value-prop="id"
                                   on-style="vm.getStyle(item)"
                                   display-prop="text"></rt-select>

getStyle eventi her item için tetiklenir ve dönen style bilgisine göre item renklendirmesi yapılır

    getStyle(item: ISelectModel): string {
            return "background-color:red";
        }

####Parametreler
item: Seçili olan model bilgisi

*Return Type:String*

     onStyle: (item: ISelectModel) => string;

**[params:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L272)** [Attr] Bu object on-fetch eventine ve newItemOptions da tanımlanan modal'a paramtere olarak geçilir.

    params: any;


**[allowClear:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtSelect.interface.ts#L183)** [Attr] Eger rt-select'in temizlenmesini engellemek istiyorsak bu attr'ü kullanabiliriz.

> NOT: Bu attr model'i readonly yapmaz sadece kullanıcı tarafindan temizlenmesini engeller,programatik olarak rt-select temizlenebilir.


    allowClear?: boolean;