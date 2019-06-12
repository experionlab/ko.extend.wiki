data-api is and attribute which helps you to fetch json data from serverside and it will automatically bind data in html with the support of knockout js.

eg:

`<div class="section-box-body" data-api="post @Model.HistoryURL:DiagnosisHistory" data-apiparameters="model.ClientId as ClientID,#diagnosisId as DiagnosisId"> `
`<span class="box-sub-title mt-20" data-bind="text:DiagnosisHistory().DiagnosisName"></span>`
   `<div class="repeat" data-bind="foreach:DiagnosisHistory().Results()">`
      `<span data-bind="text:Year"></span>`
 `</div>`
 `</div>`

Take a look at this code.. data-api helps us to remove redundant model initializing and $.ajax calling functions.
Here data-apiparameters will help you to add server model values. ko.binder will automatically create a model with the parameters you given in data-apiparameters attribute.

You can update any model values dynamically like below example.
Also the update javascript functons have some rules to keep the scope of variables.

`var DiagnosisHistory = {`
    `Parameters: function(model) {`
        `if ($viewModel.ClinicalStatus()) {`
            `model.StatusId = $viewModel.ClinicalStatus().Id();`
        `}`
        `return model;`
    `},`
    `Update: function(result) {`
        `return result;`
    `}`
`};`

Here the Parameters function will  call automatically after initialize the model values to the server.
And Update function will call after fetch the results from server.
> You must return the data after data modification.

Examples with definition

Post Method Examples
***
`data-api = post @Model.HistoryURL:Results as DiagnosisHistory`<br/>
`definition:method serverpath     :Json Field data-bind ViewModel Name     `
***
`data-api = post @Model.HistoryURL:DiagnosisHistory`<br/>
`definition:method serverpath     :data-bind ViewModel Name  `   
***
Get Method Examples
***
`data-api = get @Model.HistoryURL:DiagnosisHistory`<br/>
`definition:method serverpath     :data-bind ViewModel Name   `
***
