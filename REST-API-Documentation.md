# WICM REST API Documentation

The Demi-WICM client exposes a northbound REST API interface than can be used to register information needed to perform the traffic flow redirection, as well as initiate the deployment of this rules. Fistly, Site A and Site B must be registered to the database.Site A&B, are the traffic source and target, necessary to the rules appliance, so that the SDN controller will know which traffic to redirect. 

Next, the information containing the network graph must be sent to the WICM, so that it can process it, extract the sequence of VIMs and with it’s turn post a series of calls to the VTN’s own REST API, in order to actually implement the required rules. These data will be typically sent by the OpenBaton platform (the NSR once it is deployed as json data), but there is an option to send them in a different manner.  

### Show SiteA
Returns json data about source user registered
* URL : /api/v1/source
* Method: GET
* Data Params: None
* Success Response:
    * Code: 20
    * Content: { source : "xxx.xxx.xxx.xxx/xx" }
* Error Response:
    * Code: 500 
Sample Call:  `curl  http://192.168.1.199:5000/api/v1/source` 

### Put SiteA
Registered source to the database. Only one supported. 
* URL : /api/v1/source
* Method: PUT
* Data Params: { "source" : "xxx.xxx.xxx.xxx./xx" }
* Success Response:
    * Code: 200 
    * Content: { “Source posted”}
* Error Response:
    * Code: 500 
    * Content : {“Did not complete, some error with the data?”}
Sample Call:  `curl  -x PUT http://192.168.1.199:5000/api/v1/source -d ‘{“source” : “192.168.10.10/32”}’ `

### Show SiteB
Returns json data about target registered
* URL : /api/v1/target
* Method: GET
* Data Params: None
* Success Response:
    * Code: 200 
    * Content: { target : "xxx.xxx.xxx.xxx/xx" }
* Error Response:
    * Code: 500 
Sample Call:  `curl  http://192.168.1.199:5000/api/v1/target`  

### Put SiteB
Registered target to the database. Only one supported. 
* URL : /api/v1/target
* Method: PUT
* Data Params: { "target" : "xxx.xxx.xxx.xxx./xx" }
* Success Response:
    * Code: 200 
    * Content: { “target posted”}
* Error Response:
    *	Code: 500 
    *	Content : {“Did not complete, some error with the data?”}
Sample Call:  `curl  -x PUT http://192.168.1.199:5000/api/v1/target -d ‘{“target” : “192.168.20.10/32”}’ `  

### Initialise Flow Set (through OPB)
Initialize the flow by registering this interface to the OPB events and receive the NSR once it is fully deployed.  
* URL : /api/v1/nfvo/init
* Method: POST
* Data Params: NSR from OPB
* Success Response:
    * Code: 200 
* Error Response:
    *	Code: 500 
    *	Content : {“Did not complete”}
* Notes: The interface will need to registered and subscribed to the automated events of OPB. In particular, the INSTANTIATE_FINISH. 
* Sample Registration: `http://192.168.1.199:5000/api/v1/nfvo/init` 

### Delete Flow Set (through OPB)
Delete the flow by registering this interface to the OPB events and receive the NSR once it is fully removed
* URL : /api/v1/nfvo/delete
* Method: DEL
* Data Params: NSR from OPB
* Success Response:
    * Code: 200 
* Error Response:
    *	Code: 500 
    *	Content : {“Did not complete”}
* Notes: The interface will need to registered and subscribed to the automated events of OPB. In particular, the RELEASE_RESOURCES_FINISH. 
* Sample Registration: `http://192.168.1.199:5000/api/v1/nfvo/delete`

### Retrieve flows set by the OPB 
* URL : /api/v1/nfvo/init
* Method: GET
* Data Params: None
* Success Response:
    *	Code: 200 
    *	Content : { "data" : {"instance_id": inst_id , "in_seg": in_seg , "out_seg": out_seg , "VIM list": [list_of_vims] } }
* Error Response:
    *	Code: 500 
    *	Content : {“Did not complete”}
* Notes: The interface will need to registered and subscribed to the automated events of OPB. In particular, the INSTANTIATE_FINISH. 
* Sample Registration: `http://192.168.1.199:5000/api/v1/nfvo/init `

### Post new Flow Set 
Posts new flow manually 
* URL : /api/v1/flows
* Method: POST
* Data Params: { "instance_id": String, "in_seg": “xxx.xxx.xxx.xxx./xx”, "out_seg": “xxx.xxx.xxx.xxx./xx”, "vims": [ { "port": VIM_Name, "order": Integer } ] }
* Success Response:
    *	Code: 200 
    *	Content : Returns data send
* Error Response:
    * Code: 500 
    * Content : {“Did not complete”}
* Sample Call: `curl -X POST http://192.168.1.203:5000/api/v1/flows  -H 'content-type: application/json'  -d '{ "instance_id": "tetst675", "in_seg": "192.168.10.10/32", "out_seg": "192.168.20.10/32", "vims": [{ "port": "pop1", "order": 0},{ "port": "pop2", "order": 1 }]}'` 
* Notes: “in_seg” and “out_seg” are siteA and siteB, or source and target. Also, the instance ID should be a should be a short sequence of letters and/or numbers, not using any special characters, as VTN does not support that.  

### Retrieve Flow Set List 
Retrieve a list of flows set previously (either by the OPB or manually) 
* URL : /api/v1/flows
* Method: GET
* Data Params: None
* Success Response:
     *	Code: 200 
     *	Content : { "data" : {"instance_id": inst_id , "in_seg": in_seg , "out_seg": out_seg , "VIM list": [list_of_vims] } }
* Error Response:
     *	Code: 500 
* Sample Call: `curl http://192.168.1.199:5000/api/v1/flows  `

### Retrieve Specific Flow 
Retrieve a specific flow, set previously (either by the OPB or manually) 
* URL : /api/v1/flows/”instance_id”
* Method: GET
* Data Params: None
* Success Response:
    *	Code: 200 
    *	Content : { "data" : {"instance_id": inst_id , "in_seg": in_seg , "out_seg": out_seg , "VIM list": [list_of_vims] } }
* Error Response:
    *	Code: 500 
* Sample Call: `curl http://192.168.1.199:5000/api/v1/flows/596k2 `