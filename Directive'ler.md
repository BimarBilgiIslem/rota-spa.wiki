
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


***

#rtMultiSelect
Çoklu seçim componenti.2 farklı modda çalışır.Normal mod ve filtre modu.

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/coklusecim.PNG)

> Eger [modelProp](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive'ler#%C3%B6rnek-) bilgisi rt-multiselect üzerinde tanımlı ise directive normal modda,eger tanımlanmaz ise filtre modunda çalişacaktir
> ####Normal Mod 
> Eger ilişkisel tablolar için kullanılacaksa (Rol,KullancıRol tablolari gibi) ngModel bilgisi,map tablosunun istediği yapıda oluşur.CRUD sayfalarda kullanılır.Detay icin [modelProp](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive'ler#%C3%B6rnek-) attr'une bakınız
> ####Filtre modu
> Genellikle listeleme sayfalarında çoklu filtre'nin oluşturulması için kullanılır.Secilen itemler ngModel'e valueProp'ta tanımlanan property'ye göre "array" olarak bind edilir.Örnegin,yukarıdaki image'daki rt-multiselect için seçilen itemların id bilgisi 2,4,6 olsun.ngModel [2,4,6] şeklinde set edilir.
> 
> **ÖNEMLİ** : rtMultiSelect model bilgisi her zaman initialize edilmesi gerekiyor.Undefined/null model atanmaması gerekiyor.Örnegin,CRUD controllerde,yeni kayit modunde,newModel methodunda initialize
> edilebilir.Edukkan [urun controller newModel methoduna](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.controller.ts#L142) bakabilirsiniz

###Binding

Bu component [rt-select](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rtselect) üzerine kuruldugu için binding işlemleri için [rt-select binding](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#combobox-binding) bölümüne bakabilirsiniz

> **Önemli**:Bu directive'in datasi [IBaseListModel](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/interfaces.ts#L220)<> tipinde olmalidir

###Attributes & Events

**[onAdd:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L167)** [Event] Bu event listeye item eklerken çalışır.Event sonucunda resolved promise döndürülürse item listeye eklenir.Rejected promise döndürülürse item eklenmez.Eger reject promise datasi olarak string verilirse ekrana toastr olarak eklenememe sebebini basar. Örnek olarak edukkan uygulamasındaki [örneğe](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.controller.ts#L163) bakabilirsiniz.

####Parametreler
args :[ [IMultiSelectedEventArgs](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L12) ] Seçili olan item i içeren args bilgisi.

*Return Value : Eklenebilme durumuna göre resolved veya rejected promise döndürmeli.*

    onAdd: (args: IMultiSelectedEventArgs) => ng.IPromise<any>;

**[onAdded:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L161)** [Event] Bu event item listeye eklendikten sonra çalışır.

####Parametreler
args :[ [IMultiSelectedEventArgs](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L12) ] Seçili olan item i içeren args bilgisi.

 *Return Value : Void*
 
     onAdded: (args: IMultiSelectedEventArgs) => void;

**[onRemove:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L156)** [Event] Bu event listeden item silinirken çalışır.Eventin sonucuna göre,eger resolved promise döndürüse item silinir,rejected promise döndürülürse item silinmez.Rejected promise datasi olarak string verilirse toastr olarak hatayi ekrana basar.

####Parametreler
args :[ [IMultiSelectedEventArgs](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L12) ] Seçili olan item i içeren args bilgisi.

*Return Value : Silinebilme durumuna göre resolved veya rejected promise döndürmeli.*

    onRemove: (args: IMultiSelectedEventArgs) => ng.IPromise<any>;

**[onRemoved:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L150)** [Event] Bu event listeden item silindikten sonra çalışır.

####Parametreler
args :[ [IMultiSelectedEventArgs](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L12) ] Seçili olan item i içeren args bilgisi.

 *Return Value : Void*
 
     onRemoved: (args: IMultiSelectedEventArgs) => void;


**[hideButtons:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L171)** [Attr] Bu attr true olarak set edildiginde action buttonlar hide edilir.

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/hidebuttons.PNG)

**[modelProp:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L57)** [Attr] Bu attr model ile map tablo arasındaki ilişkiyi gösteren property'nin adıdır.

####örnek : 
Kullanıcı rollerini rt-multiselect ile göstermeye çalişalım.Rol tablosu id ve adi şeklinde alanlara sahip olsun.KullanıcıRol tablosuda id,kullanıcıId ve rolId bilgileri olsun.

Bu bilgilere göre rt-multiselect tanımı aşagidaki gibi olmalı

      <rt-multi-select items="vm.roller
                       value-prop="id"                                         
                       model-prop="rolId"                                         
                       display-prop="adi"
                       ng-model="vm.model.pazarlamaci"></rt-multi-select>
                      
Bu tanımla,eger id degeri 5 nolu rol'ü listeye ekledigimizde,yeni eklenen item (KullanıcıRol) model yapısı aşagidaki şekilde oluşacaktir
 

     {
    	 id:0,
    	 rolId:5
    	 modelState: 4 //Added
     }
  
  Böylece herhangi başka map işlemi yapmadan,server'in istediği yapıda model bilgisini elde etmiş oluyoruz.

*Ayrıca edukkan demo uygulamaısndaki ilişkiliUrun tanımının rt-multiselect ile nasil yapıldığını [buradan](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.html#L130) inceleyebilirsiniz*

**[selectionProp:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiSelect.interface.ts#L61)** [Attr] Bu attr, item'ların yanında seçim radio buttonu nu gösterir.Value degeri,model üzerindeki secim yapılacak property'nin adı olmalıdır

Örnek olarak booking'e ait pazarlamaci bilgilerini ekliyoruz ve ayrıca varsayılan pazarlamacıyı secmek istiyoruz.BookingPazarlamaci tablomun yapısında "varsayilanMi" alanı mevcut."selectionProp" alanına bu field'i veriyoruz.


            <rt-multi-select items="vm.bkgService.users"
                                 value-prop="id"                                 
                                 model-prop="kullaniciId"
                                 selection-prop="varsayilanMi"
                                 display-prop="adi"                               
                                 ng-model="vm.model.pazarlamaci"></rt-multi-select>
Eğer id degeri 5 nolu kullanıcıyı sectigimizde,item model yapısı aşagidaki şekilde oluşacaktir.Secimi kaldirip başka item sectigimizde ise yeni secilen true digerleri false olucaktir

    {
    	id:0,
    	kullanciId:5,
    	varsayilanMi:true
    	modelState:4//Added
    }

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/multisecili.PNG)
***

#rtDatePicker

Saat/Gün/Ay/Yıl seçim componenti.Farklı configurasyonlara göre farkli zaman birimlerini seçebilirsiniz

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/datepicker.PNG)


Kullanımı basittir.

    <rt-date-picker ng-model="vm.model.bkgTarihi"></rt-date-picker>

şeklinde tanımlama yaparak yukarıdaki image'daki gibi bir picker elde ederiz.ngModel'e set edilen tarih her zaman ISO-8601 [javascript Date](http://www.w3schools.com/jsref/jsref_obj_date.asp) obje'sidir. 

Picker'dan seçilen tarih bilgisinin formatı [rota global constants](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/config/constants.ts#L10) tanımlanmiştir.Eger değiştirilmesi isteniyor ise [config](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/config/config.ts#L31) üzerinden değiştirilebilir

###Attributes & Events

**[dateFormat:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDatePicker.ts#L10)** [Attr] Bu attr picker'in hangi zaman birimini seçeceğini ifade eder ve aşagidaki değerleri alır.

    dateFormat: "day" | "time" | "month" | "year";

 - **day** : Sadece gün seçimini listeler ve  seçer, zaman 00:00 olarak set edilir.
 - **time** : Gün + zaman bilgisini listeler ve seçer.
 - **month** : Sadece ay bilgisini listeler ve seçer.Gün ayın ilk gunu olarak,zaman 00:00 olarak set edilir.
 - **year** : Sadece yıl bilgisini secer.Ay yılın ilk ayı,gün ayın ilk gunu olarak,zaman 00:00 olarak set edilir..

**[minuteStep:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDatePicker.ts#L11)** [Attr] Zaman seçiminde saat/dakika adım bilgisinin aralığını ifade eder.Varsayilan [5](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/config/constants.ts#L17)'dir.


> Not: Tüm proje genelinde minuteStep bilgisi değiştirilmek isteniyorsa config'den set edilebilir

    minuteStep: number;


**[onSelected:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDatePicker.ts#L20)** [Event] Tarih model bilgisi değiştigi zaman tetiklenen event.

####Parametreler
date: Seçili olan tarih bilgisi
*Return type:Void*

    onSelected: (date: any) => void;
    

**[minDate:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDatePicker.ts#L22)** [Attr] Seçilebilecek alt tarih limitini belirtir.

      minDate: Date;

**[maxDate:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDatePicker.ts#L23)** [Attr] Seçilebilecek üst tarih limitini belirtir.

      maxDate: Date;


> Edukkan demo uygulamasındaki [rt-date-picker kullanımı](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.html#L119) incelenebilir.


***

#rtNumber

Sayı girişlerinde kullanılan directive'dir.

Kullanımı aşagidaki gibidir.Verilen 2 değeri virgülden sonraki fractional part'in kac basamakli olucagini ifade eder.

    <input type="text" rt-number="2" ng-model="vm.model.birimFiyat" />

###Attributes

**[rtNumber:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtNumber.ts#L3)** [Attr] Virgülden sonraki fractional part kısmının basamak sayısıdır.Eger belirtilmez ise sadece tam sayı girişi yapılabilir.

    rtNumber: number;

**[minValue:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtNumber.ts#L4)** [Attr] Girişine izin verilen minumum değerdir.

     minValue?: number;

**[maxValue:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtNumber.ts#L5)** [Attr] Girişine izin verilen maximum değerdir.

     maxValue?: number;

> Edukkan uygulamasındaki [rt-number kullanımı](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.html#L81) incelenebilir


***

#rtForm

HTML Form elementinin rota'daki karşılığıdır.
Görevi ;

 - Validasyon işlemleri
 -  Angular child form validasyon fixleri
 - HTML5 enter submit davranışını disable etmek
 - HTML5 validasyon'unun disable etmek


###Attributes

**[name:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtForm.ts#L2)** [Attr] Angular validasyonları için gerekli olan form name attribute'ü dür.Child formlar için [ng-form directive'](https://docs.angularjs.org/api/ng/directive/ngForm)i olarak render olur.

> Varsayilan form name [rtForm](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/config/constants.ts#L106) dur.Child form lar icin name belirtmek validasyon için zorunludur.

***

#rtGrid

*Listeleme sayfalarında* kullanılan grid ([ui-grid](http://ui-grid.info/) wrapper) directive'idir.Temel kullanımı parametresiz,aşagidaki gibidir.

**Listeleme sayfası haricindeki kullanımlarda veya listeleme sayfasındaki parametresiz default grid'in haricindeki grid kullanımlarında,options belirtilmesi gerekmektedir.**

    <rt-grid></rt-grid>

Varsayilan olarak edit/sil button grubu her satir için eklenir,istenirse bu buttonlar kaldirılabilir.

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/grid.PNG)

Edukkan uygulamasındaki urunler [grid örneğine](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urunler.html#L35) bakabilirsiniz

> Listeleme sayfalarındaki detaylı kullanım için [BaseListController](https://github.com/BimarBilgiIslem/rota-spa/wiki/Controller%27lar#baselistcontroller) sınıfına bakabilirsiniz.

###Attributes

**[gridOptions:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtGrid.ts#L7)** [Attr] Grid'e ait ayarların oldugu objedir.[IGridOptions](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/base/interfaces.ts#L494) tipine olmalıdır.BaseListController'daki default [options](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/base/baselistcontroller.ts#L250) incelenebilir.

> Grid verisi için **data** ve kolon bilgileri için **columnDefs** property'leri nin tanımlanmasi gerekmektedir.Diğer property'ler opsiyoneldir.

    gridOptions?: string;

####Örnek

Html

    <rt-grid grid-options="vm.urunlerGridOptions"></rt-grid>

Controller

    urunlerGridOptions : IGridOptions;
    this.urunlerGridOptions = { data : [{userName:"John"}] , columnDefs:[{field:'userName'}]};


**[gridFeatureList:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtGrid.ts#L12)** [Attr] Grid'in hangi temel davranışlarda bulunacağı bilgisini taşıyan attribute'dür.

*ui-grid-selection ui-grid-pinning ui-grid-pagination ui-grid-exporter ui-grid-resize-columns* gibi [değerler](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/config/constants.ts#L66) alabilir.Grid [standart](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/config/constants.ts#L68) olarak *ui-grid-pagination ui-grid-exporter* Bu extensionlar ile ayrıntılı bilgi [ui-grid](http://ui-grid.info/) sayfasına bakabilirsiniz

Örnegin grid'in her satırına seçim checkbox'i eklemek istiyorsak 

    <rt-grid grid-feature-list="ui-grid-pagination ui-grid-exporter ui-grid-selection"></rt-grid>

şeklinde olmalıdır.

Eger grid'de tüm özelliklerini aktif etmek istiyorsak,kısaca aşagidaki gibi yazabiliriz.

    <rt-grid grid-feature-list="full"></rt-grid>


**[height:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtGrid.ts#L16)** [Attr] Gridin yüksekligidir.Pixel olarak tanımlanmalıdır.

    height: number;



***

#rtFocus

Hangi elementin aktif olucağını set eden directive'dir.Hangi kontrol aktif olucaksa,o kontrol üzerine eklenmelidir.

    <input type="text" ng-model="vm.filter.urunAdi" rt-focus />

Yukardaki örnekte input elementinin olduğu html açılırken ,input elementi aktif kontrol olucaktır.

> **Önemli Not** : Bir HTML sayfasında sadece bir tane rtFocus directive'i tanımlanmalı

###Attributes

**[rtFocus :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtFocus.ts#L3)** [Attr] Eger form içinde aktif kontrol'ü dinamik değiştirmek istiyorsak,bu attr 'ü kullanmalıyız.Verdiğimiz değer izlenip ,her değişiminde tekrar focus  olucaktir.

      <input type="text" ng-model="vm.model.kodu" rt-focus="vm.isNew"/>

Yukardaki örnekte "vm.isNew" attr her değiştiğinde input tekrar focus olucaktir

Edukkan uygulamasındaki [ürün sayfasına](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.html#L42) örnek için bakabilirsiniz


> Aktif kontrolun stilini [$active-control-bg](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/Content/scss/rota/libraries/_variables.scss#L37) değişkenini set ederek değiştirebilirsiniz


***

#rtButton

Rota,HTML [Button](http://www.w3schools.com/tags/tag_button.asp) directive'idir.

    <rt-button text="Image upload" icon="adjust" click="vm.uploadAndCrop()" ></rt-button>

şeklindeki bir rtButton aşagidaki render olur.

    <a class="btn btn-primary" ng-click="vm.uploadAndCrop()">
                    <i class="fa fa-adjust"></i> Image upload
                </a>

rtButton kullanmanın avantajları nedir.

 - Daha minimal kod yazıyosunuz
 - click eventi sonucunda promise dönüyorsa,otomatik olarak ikonu infinite ajax ikonu ile ,texti "Lütfen bekleyiniz" ile replace eder.Ayrıca promise bitene kadar button disable olur.
 - shortcut attr ile buton click eventine kısayol atayabiliriz

###Attributes

**[text:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L9)** [Attr] Button text bilgisi

     text: string;

**[textI18n:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L9)** [Attr] Button localizaed text bilgisi

     textI18n: string;

**[icon:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L12)** [Attr] Button font-awesome icon bilgisi.sadece "fa-" dan sonra gelen key bilgisi yazılmalı.

    icon: string;


**[color:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L81)** [Attr] Button bootstrap stili.Kullanılabilen [stiller](http://www.w3schools.com/bootstrap/bootstrap_buttons.asp) 

**[click:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L14)** [Event] Button click eventi.

    click(e: ng.IAngularEvent): ng.IPromise<any> | any;

####Parametreler

e:Angular event parameter

*Return Type : Promise veya void*


**[size :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L83)** [Attr] Button size'i.
lg,md,sm,xs değerlerini alabilir.


**[iconToRight:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L3)** [Attr] Text bilgisini solda icon'u sağda olucak şekilde render eder.

    iconToRight: boolean;

**[shortcut :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtButton.ts#L4)**  [Attr] Button click eventine keyboard kısayolu bağlamak için kullanılır.Kısayollar için  bilgi almak için [buraya](http://chieffancypants.github.io/angular-hotkeys/) bakabilirsiniz

    shortcut: string;


***
#rtCrudButtons

CRUD sayfalarda kullanılan button grubu directive'idir.

 - Yeni Kayıt
 - Kaydı Kopyala
 - Kaydet
 - Kaydet & Devam et
 - Geri Al
 - Sil

buttonlarını içerir 

    <rt-crud-buttons></rt-crud-buttons>


![enter image description here](https://dl.dropboxusercontent.com/u/31471810/crudbuttons.PNG)


Buttonlar modelin dirty durumuna,formun valid olma durumuna ve yeni/düzeltme moduna göre disable veya enable olur.

BaseCurudController'da tetikledigi eventler aşagidaki gibidir.İhtiyac olursa bu eventler override edilebilir

 - *Yeni Kayıt* : initNewModel()
 - *Kaydı Kopyala* : initNewModel(true)
 - *Kaydet* : initSaveModel()
 - *Kaydet & Devam et* : initSaveAndContinue()
 - *Geri Al* : revertBack()
 - *Sil* : initDeleteModel()

> Buttonların görünürlükleri ile ilgili [BaseCrudController](https://github.com/BimarBilgiIslem/rota-spa/wiki/Controller%27lar#basecrudcontroller) sayfasına bakmalısınız.
Edukkan urun crud sayfasındaki [örneğe](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.html#L2) bakabilirsiniz

####Button Shortcuts

Her button'a atanmiş kısayollar mevcuttur.Aşagidaki gibidir.

 - Yeni Kayıt (**ctrl +ins**)
 - Kaydet (**ctrl + enter**)
 - Kaydet & Devam et (**ctrl+shift+ins**)
 - Geri Al (**shift+del**)
 - Sil (**ctrl+del**)

***
#rtListButtons

BaseListController sayfalarından miras alan listeleme sayfaları için button grubudur.

 - Ara
 - Dışarıya Aktar
 - Temizle
 - Yeni kayıt

buttonlarını içerir.

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/listbuttons.PNG)

"Ara button'u" form'un valid olma durumuna göre enable/disable olucaktır.

BaseListController'da tetikledigi eventler aşagidaki gibidir.İhtiyac olursa bu eventler override edilebilir

 - *Ara* : initSearchModel()
 - *Dışarıya Aktar* : exportGrid(/*Seçilen moda göre parametre değişcektir*/)
 - *Temizle* : clearAll()
 - *Yeni kayıt* : goToDetailState()


***
#rtReportButtons

Reporting için kullanılan işlemlere ait button grubudur.


      <rt-report-buttons report-name="MaliyetRaporu" filters="vm.filter"></rt-report-buttons>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/repotingbutton.PNG)

Raporu farkli tiplerde download eder veya pdf/rdf tipinde modal pencerede gösterir


###Attributes

**[reportName:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtReportButtons.ts#L3)** [Attr] Raporun SSRS rdf adi.

    reportName: string;


**[filters :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtReportButtons.ts#L4)** [Attr] Raporun alacağı filtre objesidir.Rapor filtre sınıfı [IBaseReportFilter](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/base/interfaces.ts#L128)'den miras almalıdır.
    
    filters: IBaseReportFilter;


> Reporting işlemleri için Reporting servisinde bakmalısınız.

***

#rtPanel

Custom [Bootstrap Panel](http://www.w3schools.com/bootstrap/bootstrap_panels.asp) directive'idir.

    <rt-panel title="Filtre Kriterleri" icon="filter">...</rt-panel>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/panel.PNG)

###Attributes

**[title:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtPanel.ts#L5)** [Attr] Panel heading title bilgisi

     title: string;

> Eger [rtHeader](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#custom-header) directive'i ile kullanılıyorsa,title h4 tagına **"panel-title"** class'ı verilmeli.


**[titleI18n :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtPanel.ts#L6)** [Attr] Panel heading lozalized title bilgisi


    titleI18n: string;

Örnek

    <rt-panel title-i18n="rota.filtre" icon="filter">...</rt-panel>


**[color:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtPanel.ts#L41)** [Attr] Bootstrap panel color bilgisi.primary,info,success,warning,danger degerleri alabilir.Varsayılan default'tur.

###rtHeader (Custom Header)

Panel header kısmını özelleştirmek istiyorsanız rt-panel içerisine rt-header directive'ini kullanmalısınız.

Örnek

    <rt-panel title-i18n="rota.filtre" icon="filter">
    <rt-header>
                        <h3 class="panel-title pull-left">
                            <i class="fa fa-cubes"></i> {{::"portal.parametreler" | i18n}}
                        </h3>
                        <div class="pull-right">
                            <a href class="btn btn-xs btn-info">
                                <i class="fa fa-plus"></i> {{::"portal.yeniParametre" | i18n}}
                            </a>
                        </div>
                        <div class="clearfix"></div>
                    </rt-header>
                    ...
    </rt-panel>


***
#rtTree

[ivh-treeview](https://github.com/iVantage/angular-ivh-treeview) directive'nin wrapper Tree directive'idir. Kullanımı aşagidaki gibidir.

    <rt-tree items="vm.treemodel"  
                     display-prop="label" 
                     children-prop="children"  
                     selection-prop="isSelected"></rt-tree>


![enter image description here](https://dl.dropboxusercontent.com/u/31471810/tree.png)

###Attributes

**[items :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtTree.ts#L7)** [Attr] Tree directive'nin hiyerarşik datası'dır.Array olarak tanımlanmalıdır.

    items: Array<any>

**[displayProp:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtTree.ts#L3)** [Attr] Ekrana basılacak olan property'sinin adıdır.

    displayProp?: string;

**[valueProp :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtTree.ts#L4)** [Attr] Value olarak hangi property'nin kullanılcagini ifade eder.

    valueProp?: string;

**[selectionProp :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtTree.ts#L5)** [Attr] CheckBox'tan yapılan seçimin hangi property'ye karşılık geldigini gösteren alan.

    selectionProp?: string;


**[childrenProp :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtTree.ts#L6)** [Attr] Child item'lari set ettiğimiz property'nin adi.

    childrenProp?: string;


***
#rtEditor

HTML RichEditor directive'idir,[ckEditor](http://ckeditor.com/) component'ini kullanmaktadır.Kullanımı aşagidaki gibidir.Herhangi bir custom attribute'u yoktur.

 

    <rt-editor ng-model="vm.model.aciklama"></rt-editor>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/editor.PNG)


***
#RtFileUpload

FileUpload directive'idir.Tekli dosya upload işlemi için kullanılır.Çoklu file upload için rtMultiFileUpload kullanılmalı.

    <rt-file-upload ng-model="vm.model.attachment"></rt-file-upload>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/fileupload.PNG)


###Attributes

**[accept :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtFileUpload.ts#L4)** [Attr] HTML [input accept](http://www.w3schools.com/TAGs/att_input_accept.asp) parametresidir

    <input accept="file_extension|audio/*|video/*|image/*|media_type">
degerlerini alabilir.

    accept?: string;

**[minSize :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtFileUpload.ts#L5)** [Attr] Min file size 

    minSize?: number;

**[maxSize :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtFileUpload.ts#L6)** [Attr] Max file size limit.Ayrıca server icin Web.config'de de httpruntime/maxRequestLength limitini de değiştirmek gerekir.
    
    maxSize?: number;

> NOT : Eger modal içerisinden çagirilacaksa Dialogs servisinde **showFileUpload** methodu kullanılabilir

***
#rtMultiFileUpload

Çoklu dosya upload işlemi için kullanılan directive'dir.Kullanımı aşagidaki gibidir.

    <rt-multi-file-upload ng-model="vm.model.tarifeDosyalari"                                               
    fileid-prop="dosyaId" on-uploaded="vm.fileUploaded(file)"                                                  download-link="/api/tarifeApi/viewfile"></rt-multi-file-upload>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/coklufileupload.PNG)

> **Önemli**:Bu directive'in datasi [IBaseListModel](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/base/interfaces.ts#L220)<> tipinde olmalidir.Ayrıca model bilgisi `IFileModel`'den miras alinmali

Örnek:

	interface IEkliDosya extends IFileModel {}
	...
	ekliDosyalar : IBaseListModel<IEkliDosya>;
	...

###Attributes
**[accept :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtFileUpload.ts#L4)** [Attr] HTML [input accept](http://www.w3schools.com/TAGs/att_input_accept.asp) parametresidir

    <input accept="file_extension|audio/*|video/*|image/*|media_type">
degerlerini alabilir.

    accept?: string;

**[fileidProp :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiFileUpload.ts#L4)** [Attr] rtMultiFileUpload directive'nin ngModel bilgisindeki "*fileId*" ye karşilik gelen property bilgisi.Opsiyoneldir.Link üzerinden download olmasını istiyorsanız bu property zorunludur

     fileidProp?: string;

**[downloadLink:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiFileUpload.ts#L9)** [Attr] Upload edilen dosyaları download etmek için sever tarafındaki url bilgisidir.Opsiyoneldir.Link üzerinden download olmasını istiyorsanız bu property zorunludur

    download-link="/api/tarifeApi/viewfile"
şeklindeki bir tanımlamada,3 nolu id'li dosya linki üzerine tıklandiginda ;

    http://api/tarifeApi/viewfile?fileId=3

şeklinde "[multipart/form-data](https://www.w3.org/TR/html401/interact/forms.html#h-17.13.4.2)" mimetype tipinde request çekilir ve dosya download edilir.

**[onUploaded:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtMultiFileUpload.ts#L12)**  [Event] Dosya upload edilirken çalişan event.Dosyanın server tarafına gönderilmesi,bu event icinde yapılır.

Örnek:

    //html
    ...on-uploaded="vm.fileUploaded(file)"...
    //controller
    fileUploaded(file: IFileInfo): ng.IPromise<IFileUploadResponseData> {
        return this.tarifeApi.fileUpload(file);
    }

    
####Parametreler
file:[ [IFileInfo](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/dialogs.interface.ts#L79) ] Upload edilen dosya

*Return Type: Promise ve datası [IFileUploadResponseData](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/common.interface.ts#L34) tipinde olmalı*


    onUploaded: (file: { file: IFileInfo }) => ng.IPromise<IFileUploadResponseData>;

***

#rtDateRange

Tarih aralık seçim directive'idir.Başlangic ve bitiş tarihlerini önceden belirlenmiş seçimlere göre hızlıca set eder.Özel seçimi yapılırsa başlangic ve bitiş için custom tarih girişi yapılabilir.

     <rt-date-range date-start="vm.filter.startTime" date-end="vm.filter.endTime" date-format="time" fixed-range="1"></rt-date-range>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/daterange.PNG)

vm.filter.startTime = Şu andan 1 gün önce
vm.filter.endTime = Şu an 

olarak set edilir.

> Yukardaki örnekteki,"Bügün" seçiminde başlangic tarihi şu andan 1 gün once,bitiş tarihi ise şu an olucaktir.Son bir hafta seçiminde,baslangic tarihi şu andan 7 gün öncesi,bitiş tarihi ise şu an olucaktir.Aynı şekilde diğerleride gün bazında çalışmaktadir. (1,7,30,180,365)


###Attributes

**[dateStart :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDateRange.ts#L30)** [Attr] Başlangic tarihi

     dateStart: Date;

**[dateEnd :](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDateRange.ts#L34)** [Attr] Bitiş tarihi

     dateEnd: Date;

**[fixedrange:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDateRange.ts#L21)** [Attr] Gün bazında tarih aralığı.

Eger 1 set edersek,"Bugun",7 set edersek "Son 1 hafta",30 set edersek "Son 1 ay" seçili olucaktir.[Detay](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDateRange.ts#L107)

    fixedRange: number;

**[set:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDateRange.ts#L15)**[Attr] Eger sadece custom tarih girişleri ekrana gelsin isteniyorsa,bu attr kullanılır.Value olarak interval gün bilgisi verilir.

     <rt-date-range date-start="vm.filter.startTime" date-end="vm.filter.endTime" date-format="time" set="1"></rt-date-range>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/datecustom.PNG)

Yukarıdaki örnekte set="1" sadece custom tarih input'larını gösterir ve tarih araliği 1 gün'dür.

**[dateFormat:](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/directives/rtDatePicker.ts#L10)** [Attr] Bu attr için [rtDatePicker](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rtdatepicker)'a bakabilirsiniz


***
#rtCallout

Bu directive validation mesajini tooltip olarak ekrana basmak için kullanılır.Kullanımı basit,herhangi bir parametre almiyor

Örnek

    <input type="text" ng-model="vm.model.kodu" rt-callout required/>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/callout1.png)

**kodu** alanı required olduğu için input uzerinde “*Bu alan zorunludur*” uyarisı çikiyor.
      

>   rtCallout , angular [builtin input type’lari](https://docs.angularjs.org/api/ng/directive/input) için
> otomatik olarak mesaj verir.*Number, url, email, required,min,max,pattern*

Örnek

    <input type="text" ng-model="vm.model.state" ng-minLength="5" rt-callout class="form-control" />

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/callout2.png)

    <input type="number" ng-model="vm.model.order" rt-callout class="form-control" />

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/callout3.png)


***

#rtValidator

Bu directive Validators ([BaseCrudController](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/base/basecrudcontroller.ts) üzerindeki [IValidators](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L57)) servisi ile birlikte çalişıyor.Bu directive ile model değişimlerinde veya input blur eventinde asenkron validasyonlar ekleyebiliriz.Bu validasyonların sonucuna görede formu invalid yaparak,Kaydet & Kaydet&Devam gibi buttonlarida disable eder.

> Edukkan uygulamasındaki [urunkoduKontrol validasyonunu](https://github.com/BimarBilgiIslem/rota-spa-demo/blob/master/RotaClientDemoApp/app/admin/urun/urun.html#L42) inceleyebilirsiniz

###Attributes

**[rtValidator:](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/directives/rtValidator.ts#L3)** [Attr] [Validasyon item](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L27) üzerindeki validasyon [adi](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L35) bilgisi.

Validasyon method yapısı aşagidaki gibi olmalı.

    (args: IValidationArgs) => IP<IValidationResult> | IP<any>

####Parametreler
args : [ [IValidationArgs](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L19) ] Validasyon ile ilgili parametreler.

*Return type : Promise.Promise datası [IValidationResult](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L6)* tipinde olmalı. Sonucun message/messageI18n validasyon sonuc bilgisi [rtCallout](https://github.com/BimarBilgiIslem/rota-spa/wiki/Directive%27ler#rtcallout) directive'ine gonderilir.

Örnek:

*Validasyon* : Girilen shortcut bilgisinin başka menude atanıp/atanmadigini kontrol ediyor ve eger tanımlı ise hata veriyor
CRUD Controller üzerindeki validators servisini kullanarak ilgili validasyonumuzu ekliyoruz.

    this.validators.addValidation({ func: this.checkShortcut, name: "checkShortCutExists", triggerOn: TriggerOn.Blur });
    

  Controller üzerindeki vadidasyon methodu
                

    checkShortcut(args: IValidationArgs): ng.IPromise<IValidationResult> {
        if (!this.common.isNullOrEmpty(args.modelValue)) {return this.menuApi.getList({ shortcut: args.modelValue, isActive: true }).then((menuler): ng.IPromise<IValidationResult> => {if (menuler.length && menuler[0].state !== this.model.state) {return this.common.rejectedPromise<IValidationResult>({ message: `Kisayol \'${menuler[0].menuName}\' menusunde kullanilmis` });                }
            });}return this.common.promise();  
             }    

Rt-validator directive’ine çalişacak validasyon’unun adini veriyoruz

    <input type="text" class="form-control" ng-model="vm.model.shortcut" rt-callout rt-validator="checkShortCutExists" />

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/validator.png)


Validasyon *[triggerOn](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L101)* enum bilgisi  “TriggerOn.Blur” olduğu için input’tan ciktiktan sonra ilgili validasyon methodu çagirilacak ve rejected promise’inin data’sindan döndüğümüz [IValidationResult](https://github.com/BimarBilgiIslem/rota-spa/blob/master/RotaTsFrameworkDemo/app/rota/services/validators.interface.ts#L6) obje’nin message veya messageI18N bilgisi kontrol üzerinde gözükecektir

> Önemli : Validasyon methodu her durumda asenkron (promise) sonuc dondurmeli.



 **Validasyon ile ilgili ayrıntılı bilgi almak için Validasyon bölümüne göz atmalısınız**


***

#rtTabs

[ui-router](https://ui-router.github.io/) ve [Angular-Bootstrap tab directive'i](http://angular-ui.github.io/bootstrap/#/tabs) ile birlikte çalışan modüler tab directive'idir.Tab sayfaları 2 farkli şekilde tanımlanabilir.

- Normal
- Sticky

Normal : Tab her değiştiğinde ilgili tab'a ait state controller yeniden initialize olur.
Sticky : Tab sadece bir kere yaratılır,Tab'a her girildiğinde mevcut controller instance bilgisi aktif olur.Sayfayi *sticky* yapabilirmek için ilgili menu bilgisinin "isStickyTab" property'sini true vermek gerekiyor

> Sticky state'ler ile ilgili detayli bilgiyi  [ui-router-extras](https://christopherthielen.github.io/ui-router-extras/) sayfasından alabilirsiniz. 

     

<rt-tabs tabs="vm.musteriTabs"></rt-tabs>

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/tabs.PNG)

###Attributes

**[tabs :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/directives/rtTabs.ts#L103)** [Attr] Tab bilgilerini içeren Array<[ITab](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/directives/rtTabs.interface.ts#L5)> tipinde data'dır.


> Not : Aşagidaki attributes ler ile ilgili detaylı bilgiyi [Angular-Bootstrap tab directive'i](http://angular-ui.github.io/bootstrap/#/tabs) sayfasından alabilirsiniz.


**[type](http://angular-ui.github.io/bootstrap/#/tabs):** [Attr] Bootstrap navigation tipi, 'tabs' veya 'pills' olabilir.Varsayilan tabs'dir.

**[justified :](http://angular-ui.github.io/bootstrap/#/tabs)** [Attr] Tab'ların bulunduğu container'i tamamen kaplayıp,kaplamayacagina karar veren attr.

**[vertical :](http://angular-ui.github.io/bootstrap/#/tabs)** [Attr] Tab'in dikey / yatay durumu

**[onSelected :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/directives/rtTabs.ts#L106)** [Event] Tab secildiginde çalişan event.



> Static tab ihtiyaciniz için  [uib-tabset](%28http://angular-ui.github.io/bootstrap/#/tabs) directive'ni kullanmalısınız.
***

#rtInclude

Bu directive [angular ngInclude](https://docs.angularjs.org/api/ng/directive/ngInclude) directive'inin wrapper'idir.Tanımladığınız şarta göre dinamik olarak hangi HTML template'inin yüklenecegine karar verir.

Örnek:

    <rt-include ng-if="vm.isDepo" name="depotarife.html"></rt-include>
    <rt-include ng-if="!vm.isDepo" name="lojistiktarife.html"></rt-include>

Yukarıdaki örnekte controller üzerindeki "*vm.isDepo*" flag'inın truty / falsy olmasına göre "*name*" attribute'unde tanımlanan HTML template'ini yükleyecektir.

**İlgili dosyayi şu anda sadece aktif menu dizininde ariyacaktir.**

###Attributes

[name :](https://github.com/BimarBilgiIslem/rota-spa/blob/818286e930909adb29d99bd41dcf9e2f17f56385/RotaTsFrameworkDemo/app/rota/directives/rtInclude.ts#L4) [Attr] Yüklenecek olan HTML template'in adi.Sadece File name ve extension'dan oluşmali.