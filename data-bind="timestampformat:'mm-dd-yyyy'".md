timestampformat is new bind handler to extend knockout js text binder (data-bind="text:Date")

examples
data-bind="text:OnSetTimestamp,timestampformat:diagnosisDateFormat"

you must define diagnosisDateFormat in your js page like<br/> 
`var diagnosisDateFormat = kendo.culture().calendar.patterns['G'];`<br/> 
or <br/> 
`var diagnosisDateFormat = kendo.culture().calendar.patterns['G'].split(" ")[0];`<br/> 
