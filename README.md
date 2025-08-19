# Document Store Example Project - README

The Amplify Fusion project export demonstrates some features of the Document Store for storing and accessing persistent data for use across integrations. The Amplify Fusion Document Store is described [here](https://docs.axway.com/bundle/amplify_integration/page/docs/manager_module/about_the_document_store/index.html).

This project is based on a clients requirements to:
* Store array of JSON data in a persistent fashion
* Query the data by key in integrations
* Expose the data via REST APIs for administration and backup and restore purposes

In this example, the Document Store variable, `LookupTable` is a Document Array with the following structure:

```json
{
    "clientId": "String",
    "srcdId": "String",
    "dstId": "String",
    "folderName": "String",
    "type": "String"
}
```

![Imgur](https://imgur.com/uVvJHaX.png)

![Imgur](https://imgur.com/vIvWUSf.png)

## APIs

The API's are exposed using the HTTP Server Connection and are as follows:

* Create entry

    ```bash
    curl --location 'https://<dataplane-hostname> : <dataplane-port>/lookuptable' \
    --header 'Content-Type: application/json' \
    --data '{
            "clientId": "client-002",
            "srcId": "675-13",
            "dstId": "239-29",
            "folderName": "Ironclad-Dynamics"
        }'
    ```

* Query data (by optional clientId query parameter)

    ```bash
    curl --location 'https://<dataplane-hostname> : <dataplane-port>/lookuptable?clientId=client-002'
    ```

    with response:

    ```json
    [
        {
            "clientId": "client-002",
            "srcId": "675-13",
            "dstId": "239-29",
            "folderName": "Ironclad-Dynamics"
        },
        {
            "clientId": "client-002",
            "srcId": "675-13",
            "dstId": "839-50",
            "folderName": "Ironclad-Dynamics"
        }
    ]
    ```

    > Note that a query with no clientId returns all data

* Delete all data

    ```bash
    curl --location --request DELETE 'https://<dataplane-hostname> : <dataplane-port>/lookuptable'
    ```

* Delete all data

    ```bash
    curl --location --request DELETE 'https://<dataplane-hostname> : <dataplane-port>/lookuptable'
    ```

* CSV Export

    ```bash
    curl --location --request GET 'https://<dataplane-hostname> : <dataplane-port>/lookuptablecsv'
    ```

    with response:

    ```
    clientId,srcId,dstId,folderName
    client-001,331-56,767-93,NebulaCore-Technologies
    client-001,331-56,456-11,NebulaCore-Technologies
    client-002,675-13,239-29,Ironclad-Dynamics
    client-002,675-13,839-50,Ironclad-Dynamics
    ```

* Bulk JSON Insert

    ```bash
    curl --location 'https://<dataplane-hostname> : <dataplane-port>/lookuptablebulkinsert?format=json' \
    --header 'Content-Type: application/json' \
    --data '[
        {
            "clientId": "client-001",
            "srcId": "331-56",
            "dstId": "767-93",
            "folderName": "NebulaCore-Technologies"
        },
        {
            "clientId": "client-001",
            "srcId": "331-56",
            "dstId": "456-11",
            "folderName": "NebulaCore-Technologies"
        },
        {
            "clientId": "client-002",
            "srcId": "675-13",
            "dstId": "239-29",
            "folderName": "Ironclad-Dynamics"
        }
    ]'
    ```

* Bulk CSV Insert

    ```bash
    curl --location 'https://axway-marketplace-design.prod.integration.us.axway.com:9443/lookuptablebulkinsert?format=csv' \
    --header 'Content-Type: text/plain' \
    --data 'clientId, srcId, dstId, folderName
    client-001, 1, 2, BondiCorp
    client-002, 3, 5, KCorp
    client-003, 2, 1, ACME
    client-004, 6, 7, XLInc
    client-005, 1, 8, AxwayCorp
    client-005, 1, 9, AxwayCorp
    client-005, 1, 10, AxwayCorp'
    ```

## Project Details

The project shown below has four services. The main one that will be used by integrations is `lookuptablequery` which retrieves a list of records that match your query. The `lookuptablequery` service and the following are used by the HTTP Server APIs.

* lookuptableinsert - insert a record into the lookup table
* lookuptableclear - clear the lookup table
* lookuptablebulkinsert - bulk insert CSV or JSON data into the lookup table

    ![Imgur](https://imgur.com/cTMaKIk.png)