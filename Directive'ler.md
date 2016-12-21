Rota framework'ü kendi içerisinde DOM interaction işlemlerini yapabilmek için bazi directive'ler kullanır
Bunlar;

 - rt-select
 - rt-grid
 - rt-focus
 - rt-callout
 - rt-validator
 - rt-form
 - rt-multiselect
 - rt-date-picker
 - rt-date-range
 - rt-button
 - rt-crud-buttons
 - rt-list-buttons
 - rt-report-buttons
 - rt-number
 - rt-tabs
 - rt-panel
 - rt-spinner
 - rt-tree
 - rt-menu
 - rt-editor
 - rt-file-upload
 - rt-multi-fileupload
 - rt-include

 
 #rtSelect
 Dropdown componenti. Combobox ve autocomplete olarak 2 farkli modda çalişir
 ####Combobox
 
	`<rt-select ng-model="vm.model.kategoriId" on-fetch="vm.kategoriApi.listeyiAl()" value-prop="id" display-prop="kategoriAdi"></rt-select>`

	Directive yüklenirken **on-fetch** eventi çalışır ve event sonucunda dönen array veya promise,rt-select'e bind edilir.**value-prop** seçilen item'ın value property'sini **display-prop**'da ekranda basılacak olan property'nin adının içerir

	####AutoComplete
	`<rt-select ng-model="vm.model.kategoriId" on-refresh="vm.kategoriApi.listeyiAl(keyword)" on-get="vm.kategoriApi.kategoriGetir(id)" value-prop="id" display-prop="kategoriAdi"></rt-select>`
		
	rt-select directive'inde girilen text (keyword) bilgisinin length değeri eğer 3 den (minAutoSuggestCharLen) fazla ise **on-refresh** eventi her keypress'de çalişarak event sonucunda dönen array veya promise'i rt-select'e bind eder.Aynı şekilde **value-prop** seçilen item'ın value property'sini **display-prop**'da ekranda basılacak olan property'nin adının içerir

	####Properties and Events
	
	
