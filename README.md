# Provision-an-Azure-Cosmos-DB-Database-AZURE-COSMOS-DB-
Serve as an Administrator for BIZco, an organisation that is migrating its primary web app from its data centre to Azure. 



At the end of the project, we accomplished the following:
1. Provisioned an Azure Cosmos DB account.
2. Created a Cosmos DB database and container.
3. Imported documents into a Cosmos DB container.
4. Tested connectivity to the Cosmos DB database.

##steps
1. Configure an Azure Cosmos DB database that will be used by the web app.
2. First, create a Cosmos DB account.
3. Next, we will create a container and then populate the container with items.
4. Finally, I test the database by using a test page provided with the web app.


## 1. Create an Azure Cosmos DB account
>>> Sign in to the Azure portal.

>>> Provision an Azure Cosmos DB account by using the values in the following table. For any property that is not specified, use the default value.
>>> Property   ---------------   Value
1. API	Azure Cosmos DB for NoSQL
2. Workload Type:	Production
3. Resource Group:	CSSClod55552305
4. Account Name:	cdb55552305
5. Location:	eastus
6. Apply Free Tier Discount:	Do Not Apply
7. Geo-Redundancy:	Disable
8. Multi-region Writes:	Disable
9. Connectivity method:	All networks

It will take approximately 2-3 minutes to deploy the Cosmos DB account.

>>> Create a container in the new database by using the values in the following table. For any property that is not specified, use the default value.
>>> Property  ---------------	Value
1. Database id (new)	realEstate
2. Container id	listings
3. Partition key	/State
4. Container throughput	Manual 400 RU/s



## 2. Populate a Cosmos DB container

Download each of the following files to your Downloads folder:
1. Storage Listing1.json
2. Storage Listing2.json
3. Storage Listing3.json

>> Upload the downloaded files as items in the listings container in the realEstate database.

>> Copy the URI for the cdb55552305 Cosmos DB account here:

>> Show and copy the PRIMARY KEY for the cdb55552305 Cosmos DB account here:


## 3. Test the connection to the Cosmos DB database from the web app

>>> Open the NoSQL test page.

It may take a minute for the NoSQL Test page to open for the first time.

>> The NoSQL Test page should be displayed.
>> On the NoSQL Test page, in Cosmos DB Uri, enter <uri>, in Cosmos DB Key, enter <key>, and then select Test.
>> The NoSQL Test page should be displayed after the test.
>> Add application settings to the wa55552305 web app by using the values in the following table. For any property that is not specified, use the default value.

Name  --------------	Value
1. ListingsUri	<uri>
2. ListingsKey	<key>



## 4. Summary
Congratulations
