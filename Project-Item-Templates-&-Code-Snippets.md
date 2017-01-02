
#Project & Item Templates
Hızlı uygulama açmak ve rota item'ları (item templates) oluşturmak için [sidewaffle](http://sidewaffle.com/) ile oluşturulmuş vs extension kurulum dosyasını [buradan](https://github.com/BimarBilgiIslem/rota-spa/blob/master/rota-tmpl.vsix) indirebilirsiniz.Proje template'i rota.spa nuget paketinin yanında `authentication,owin,webapi,signalR` gibi server tarafı için gerekli olan nuget paketlerinide içermektedir.

Kurulumu yaptıktan sonra,new project template'lerine Rota SPA App uygulaması gelicektir. 
*Path : Visual C#/Web/Rota Web Apps/Rota SPA App*

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/new-project.PNG)

Yeni Rota SPA App açtıktan sonra tüm nuget'leri restore ediyoruz ve böylece kod geliştirmeye hazır boş bir MVC uygulaması elde etmiş oluyoruz

![enter image description here](https://dl.dropboxusercontent.com/u/31471810/rota-items.PNG)

#Code Snippets

Directive ve custom HTML layout ları için [rota snippets pack](https://github.com/BimarBilgiIslem/rota-spa/blob/master/rota-snippets.vsix)'i indirebilisiniz.Kullanılabilir snippet'ler aşagidaki gibidir.

| shortcut| Açiklama |
|---------|-------------------------------|
| rtcrud  | CRUD controller HTML template |
| rtlist  | LIST controller HTML template |
| rtlay   | Bootstrap column template     |
| rttable | Bootstrap ngrepeat table      |
| rtpnl   | Panel directive               |
| rtcpnl  | Custom header panel directive |
| rtsel   | rtSelect directive            |
| rtmsel  | rtMultiSelect directive       |
| rtdate  | rtDatePicker directive        |
| rtdater | rtDateRange directive         |
| rtmfile | rtMultiFileUpload directive   |
| rttab   | rtTabs directive              |