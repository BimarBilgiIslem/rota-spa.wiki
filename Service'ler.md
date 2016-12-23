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

    this.logger.toastr.success({message:''Are you the six fingered man?});


![enter image description here](https://dl.dropboxusercontent.com/u/31471810/toastr.PNG)


###Notification

Sayfa'nın üst kısmına aşagidaki gibi mesaj alanı açarak,kullanıcıyı bilgilendirir.Kapanması için kullacının (X) butonundan kapatması gereklidir.

    this.logger.notification.info({message:'Bu sayfa okuma amaçlıdır,değişiklik yapamazsınız !'});

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/notfication.PNG)

###Console

[Angular log](https://docs.angularjs.org/api/ng/service/$log) servisini kullanır.Verilen mesajlar developer tools/console'da çıkar.Sadece *development* sürecinde mesajlar verilir.


***
