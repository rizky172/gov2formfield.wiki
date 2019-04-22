### Welcome to the gov2formfield wiki!

***
### Tag
***
`<gov2formfield :action="action"></gov2formfield>`
***
### Property
***
* fieldUrl: type -> String ** //
* action: type -> String ** //
* show: type -> Boolean ** //
* parent_id: type -> Number ** //
### Data
***
* isConfirm: false
* isOpen: false
* submit: 'Add'
* fields: []
* delData: ''
* isDel: true
* isHasChildren: false
* isDisabled: []
* form: new Form(this.fields)
* scrollOptions: easing: 'ease-in'
* selected: []
***
### Methods
***
* toggleClick ** fungsinya mengubah nilai var isPresed ke nilai selain yang sedang terkandung
* resetButton ** fungsinya mengubah nilai var isPresed ke false
### Created
***
* resetButton ** listen event dengan value resetButton, jika ada eksekusi method resetButton di atas