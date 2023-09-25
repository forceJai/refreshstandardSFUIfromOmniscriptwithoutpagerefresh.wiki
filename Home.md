OmniStudio: Refresh Standard SF UI component data without page refresh/without PubSub/without Platform Event  after you update data from Omniscript



Use Case:  

An Omniscript/LWC is updating record(ContextId)/records(multiple objects along with context object). Salesforce standard UI components like related lists, details or related records are also exposed on the same UI or in the already opened tab. Without this fix, Salesforce standard UI is not getting updated on saving the record via Omniscript/LWC
On saving of record in Omniscript, Salesforce standard components data should update as well.

OmniScript updating field on Same Tab that is exposed on related record section
OmniScript updating field on different Tab that is exposed on detail or related record section - Oppotunity’s related Case
Issue Video:
https://drive.google.com/file/d/1PpIuL2fOvLzxbxrKG8U1V1cVLtOdi2Gx/view?usp=sharing

Solution working Video:
https://drive.google.com/file/d/1VfovouyiAMgHyv3UWavfgV88F9nraY48/view?usp=sharing

 You will get the following components as part of the solution:

1. Two LWCs for different use cases:
    1. Usage: If Omniscript is updating SF with Integration Procedure action(Similarly for Dataraptor Post Action can be extended for other actions as well). 
        1. Input: 
            1. OmniJsonData
            2. Integration Procedure Name that will update the data 
    2. Usage: LWC can be placed anywhere in UI. LWC is updating SF data and needs to update Salesforce standard UI
        1. Input:
            1. RecordId 



Concept:

Salesforce Standard UI is rendered via Lightning Data Service. On a load of lightning flex page, LDS brings the data in the cache. LDS cache can be updated via RecordApi, solution will use the Recordapi to update the cache and data will be updated on UI without refresh. 


Steps

1. Add custom LWC in the OS
2. 
3. Add the ip-name  custom lightning web component properties - this will hold IP Name


LWC CODE

Generic LWC Component is here:
https://drive.google.com/drive/folders/1lYb2u-1OMpVgO7EL-5h6RfMY-VBhbyd1?usp=sharing

JS

import { LightningElement,api, track } from 'lwc';
import { OmniscriptBaseMixin } from "vlocity_ins/omniscriptBaseMixin";
import { notifyRecordUpdateAvailable } from 'lightning/uiRecordApi'; 

export default class RefreshSFUIfromOmniscript extends OmniscriptBaseMixin(LightningElement) {
    @api omniJsonData;
    @track processingIP = false;
    @api ipName;
    SaveDataEvent(){
        console.log('IP Name: '+this.ipName);  
        const params = {
             input: this.omniJsonData,
            //Incase of Standard Omnistudio Package please use omnistudio namespace
             sClassName: "vlocity_ins.IntegrationProcedureService",
            //This IP name can be passed from the Omniscript via custom lightning web component properties 
             sMethodName: this.ipName,
             options: "{}",
          };
          this.processingIP = true;
          this.omniRemoteCall(params, true).then((response) => {
             let statusResponse = response.result.IPResult;
             if (statusResponse.success == false) {  
             } else {
                var jsonData = JSON.parse(JSON.stringify(this.omniJsonData));
                var cont = jsonData?.ContextId;
                //Multiple Record Ids will passed refer to the usage document https://salesforce.quip.com/OziSAdpj5HdZ
                notifyRecordUpdateAvailable([{recordId: cont}]);
             }
             this.processingIP = false;
          });
    }
}



**Also, You can pass multiple recordIds to update the salesforce standard UI 

                  var jsonData = JSON.parse(JSON.stringify(this.omniJsonData));
                  var Acc = jsonData?.CaseAccountId;
                  var cas = jsonData?.ContextId;
                  var opty = jsonData?.CaseOppId;
                  notifyRecordUpdateAvailable([{recordId: Acc, recordId: cas, recordId: opty}]);


