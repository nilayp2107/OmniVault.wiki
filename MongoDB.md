# Basics of MongoDB

MongoDB is a document based database. MongoDB Database has four components like relational Database.
<table>
<tr>
<th>Relational Database</th>
<th>MongoDB</th>
</tr>
<tr>
<th>Database</th>
<th>Database</th>
</tr>
<tr>
<tr>
<th>Table</th>
<th>Collections</th>
</tr>
<tr>
<th>Rows</th>
<th>Documents</th>
</tr>
<tr>
<th>Column</th>
<th>Field</th>
</tr>
</table>

## How to start the MongoDB server
Go to the mongodb download directory>bin the type the following command.
<pre>
<code>./mongod --dbpath /Users/nilaypatel/Documents/MongoDB-data</code>
</pre>


# Connect MongoDB with Node.js
To connect MongoDB using Node.js copy the code:
<pre>
<code>const { MongoClient } = require('mongodb');

const url = 'mongodb://127.0.0.1:27017';
const database = 'Users'
const client = new MongoClient(url);

async function getData(){
    let result = await client.connect();
    let db = result.db(database);
    let collection = db.collection('superadmins');
    let response = await collection.find({}).toArray();
    console.log(response);
    console.log('connected');
}</code>
</pre>
