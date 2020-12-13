### Download CouchDB from from below link:

For Mac:
https://docs.couchdb.org/en/latest/install/mac.html#installation-using-the-apache-couchdb-native-application

For Windows:
https://docs.couchdb.org/en/stable/install/windows.html

### To create a bucket using CLI:

 > Go to Couchbase tools directory:

>  For Mac:

>  `cd /Applications/Couchbase\ Server.app/Contents/Resources/couchbase-core/bin`

>  For Windows:
>  
>  `cd C:\Program Files\Couchbase\Server\bin`

>  Run the following command to create WebSite Bucket:

>  `./couchbase-cli bucket-create -c localhost:8091 --username UserName \`
>  `--password Password --bucket WebSite --bucket-type couchbase \`
>  `--bucket-ramsize RamSizeInMB`

### Use cbq shell to query and update data from Couchbase Server:

 Go to Couchbase tools directory:

 For Mac:

 `cd /Applications/Couchbase\ Server.app/Contents/Resources/couchbase-core/bin`

 For Windows: 

 `cd C:\Program Files\Couchbase\Server\bin`

 To insert data into bucket:

 `INSERT INTO `WebSite` (KEY, VALUE) VALUES ("UniqueKey", { "url" : "Url", "title" : "Title","description":"Description" });`

 To enabled index:

 `CREATE PRIMARY INDEX ON `WebSite`;`

 To Query table:

 `select * from `WebSite`; `


