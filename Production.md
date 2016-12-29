
Optimizasyon sonucu rota framework 2 dosyaya bundle olucaktır.

 1. vendor.index.js
 2. startup.js

####vendor.index.js
Bu dosya tüm core ve vendor dosyaların minified versiyonlarını barındırır.~1.2 mb civarıdır
####startup.js
Bu dosya tüm framework dosylarının minifed versiyonlarını barındırır.~55 kb civarıdır

####CSS
CSS dosyalarıda generate edilen `site.css` dosyasını `index.min.css`' minified eder.~45 kb civarıdır

#Optimizasyon
Optimizasyon için [node.js](https://nodejs.org/en/) tabanlı [r.js](http://requirejs.org/docs/optimization.html) kütüphane'sini kullanıyoruz

Aşagidaki nodejs expression'lerini çaliştirarak production dosyalarını hazirlayabilirsiniz.Burda nodejs kurulu ve `r.js` dosyasının aynı konfigurasyon dosyaları ile aynı folder'da oldugu varsayilmaktadir.

    node r.js -o build.config.js
    node r.js -o build.config.css.js

##JS optimizasyonu
Optimizasyon sonucu tüm JS production dosyaları **dist** klasörüne çıkartılacaktır.
Javascript dosyalarını optimize etmek için aşgidaki konfigurasyon dosyası kullanılabilir.

//build.config.js

    ({
        baseUrl: "../app",
        mainConfigFile: "../app/rota/config/main.js",
        dir: "../dist",
        preserveLicenseComments: false,
        locale: "tr-tr",
        optimize: "uglify2",
        uglify2: {
            mangle: false
        },	
        onBuildWrite: function (name, path, contents) {		
            //Olusan config dosyasindali baseUrl yi dist olarak değiştiriyoruz
            if (name === 'rota/config/main') {
                contents = contents.replace('app', 'dist');
            }
    
            return contents;
        },
        paths: {
            "signalr.hubs": "empty:"
        },
        removeCombined: true,
    	writeBuildTxt:true,
        modules: [           
            {
                name: "config/vendor.index"
            },
            //Rota Infrastructure
            {
                name: "startup",
                exclude: ["config/vendor.index"]              
            }            
        ]
    })
    

> **Development dosyaları *app* klasörünün altındayken production dosyaları *dist* klasörünün altına kopyalanacaktir.**

##CSS optimizasyonu

Css dosyaları için aşagidaki konfigurasyon dosyasi kullanılabilir.

//build.config.css.js

    ({
        cssIn: '../Content/css/site.css',
        out: '../Content/css/index.min.css',
        optimizeCss: 'default'
    })