Rota varsayilan olarak sadece Türkce ve Ingilizce destekler.Çevrim işlemleri için [requireJs i18N plugin](https://github.com/requirejs/i18n)'i kullanılır.Bu plugin aktif culture'e göre server taraftan ilgili localization key/value dosyasini client'a indirir.

Bu dosyalar `app` klasörünün altında `resources` dizini altında olmalidir.nls klasör yapısı için ilgili plugin'i inceleyebilirsiniz.

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/i18n-file-str.PNG)


app/resources/nls klasörünün altına ilgili culture bilgisine gore 2 adet klasör mevcuttur.`tr-tr ve en-us`
İlgili culture klasörler'inin altına aşagidaki yapıda ayrı ayrı js dosyasi eklenmeli.

    define({
        todo: {
            todolist: 'Todo List',
            todo: 'Task',
            done: 'Done',
            states: {
	            deleted : 'Deleted',
	            added : 'Added'
            }
        }
    });

>  Her nested object,octate ile ayrılarak ifade edilir. `todo.states.deleted` gibi
>  Rota'nin kendi kullandığı localization resource dosyaları [rota/resources](https://github.com/BimarBilgiIslem/rota-spa/tree/f38a02fbbc33d3ba17634396d6797973a22e2d55/RotaTsFrameworkDemo/app/rota/resources/nls) altındadir.`rota.*` ile başlar.

Localization işlemleri 3 farklı şekilde olabilir.Directive,filter ve servis ile.

##i18n directive

    <h1 i18n="rota.tamam"></h1>

i18n attr value degeri olarak key bilgisini veriyoruz

##i18n filter

    <h1>{{"rota.tamam" | i18n}}</h1>
    
##Localization service

[Localization](https://github.com/BimarBilgiIslem/rota-spa/wiki/Service%27ler#localization) service'ini inceleyebilirsiniz.


#Dinamik resources

Eger DB'den ilgili resource bilgilerini yüklemek isterseniz aşağıdaki şekilde `Resource`servisini inject edip extend edebilirsiniz.


	
	//startup.ts
    import * as dynamicresource from "...";
    
    App.run(['Resource', (resource: any): void => {
            //Extend resources from server to statics
            resource = angular.extend(resource, dynamicresource);           
        }
    ]);


