
<h2>MongoDB</h2>

<div>
	Team, here is the training lesson for today: 
	Day One: MongoDB

	Objectives: By the end of today, you should be able to:
	-->Describe what type of database Mongo is and how it differs from databases like MySQL or Oracle
	-->Be able to create a database and collection in Mongo;
	-->Be able to insert, modify, retrieve, and remove simple documents.

	
	Tutorial URL: http://www.w3resource.com/mongodb/introduction-mongodb.php
	<a src="http://www.w3resource.com/mongodb/introduction-mongodb.php" >Tutorial</a>

	Follow-up/Discussion Questions: At the end of the day, we expect you to be 
		able to answer the following questions and provide support:

		-->Why do you think MongoDB could be a strong choice for this project? If you have 
			experience with other database types, why might they be better or worse than MongoDB?
			
			MongoDB will work well with this project becaue the data we will be processing will not be
			uniform.  Many articles / sources of information will be missing variables such as authors,
			dates, citations, etc. or contain addition values which need to be stored. These missing and additional
			values can be handled more easily with MongoDB.  Having worked with SQL, altering a table to include
			additional fields later in the process is messy.  MongoDB's document model allows fields to be added to 
			documents at any time.  For example, if our group decides the time of day an article is published is vital
			to determining its credibility down the line then we can updates all the documents where a publication
			date was included with the original source and disrgard those without.
		
		-->What risks/challenges, if any, do you have to consider with a database like MongoDB
			which you may not have to consider with a database like MySQL? Why?
		
		-->What might be some of the collections in the database for this project?

</div>


<div>
	Debian (does not work)
	1. sudo apt-get update
	2. sudo apt-get install dirmngr
	3. sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6

	<div>
		<h3>Overview</h3>
		<h4>Advantages</h4>
		<ul>
			<li>Document Model : add and remove fields from documents whenever necessary</li>
			<li>Do Not Support Transactions : scale horizontally easier, </li>
			<li>Strict Consistency : good for 'fire-and-forget' operations with low-value data (logging)</li>
		</ul>
		<h4>Disadvantages</h4>
		<ul>
			<li>No Join Operation : not possible</li>
			<li>Ram Limitation : should use 64bit-systems for optimal performance</li>
			<li></li>
		</ul>
	</div>		
	
	
	<h4>Install</h4>
	<h6>https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-16-04</h6>
	<h6> Must be ubuntu, did not work correctly on Kali/Debian</h6>
	<ul>
		<li> 1. sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv EA312927</li>
		<li> 2. echo "deb http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.2.list</li>
		<li> 3. sudo apt-get update</li>
		<li> 4. sudo apt-get install -y mongodb-org</li>
		<li> 5. Create File: /etc/systemd/system/mongodb.service
					[Unit]
					Description=High-performance, schema-free document-oriented database
					After=network.target

					[Service]
					User=mongodb
					ExecStart=/usr/bin/mongod --quiet --config /etc/mongod.conf

					[Install]
					WantedBy=multi-user.target
		</li>
		<li> 6. sudo systemctl start mongodb</li>
		<li> 7. sudo systemctl status mongodb</li>
		<li> 8. sudo systemctl enable mongodb</li>
	</ul>
	
	http://www.w3resource.com/mongodb/mongodb-query-and-projection-operators.php
	<div class="table-responsive">
		<table class="table table-bordered">
			<tbody>
				<tr>
					<th>Name</th>
					<th>Description</th>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-conditional-operators.php" target="_blank">$gt</a></td>
					<td>Matches values that are greater than the value specified in the query.</td>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-conditional-operators.php" target="_blank">$lt</a></td>
					<td>Matches values that are less than the value specified in the query.</td>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-conditional-operators.php" target="_blank">$gte</a></td>
					<td>Matches values that are greater than or equal to the value specified in the query.</td>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-conditional-operators.php" target="_blank">$lte</a></td>
					<td>Matches values that are less than or equal to the value specified in the query.</td>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-ne-operators.php" target="_blank">$ne</a></td>
					<td>Matches all values that are not equal to the value specified in the query.</td>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-in-operators.php" target="_blank">$in</a></td>
					<td>Matches any of the values that exist in an array specified in the query.</td>
				</tr>
				<tr>
					<td><a href="http://www.w3resource.com/mongodb/mongodb-in-operators.php" target="_blank">$nin</a></td>
					<td>Matches values that do not exist in an array specified in the query.</td>
				</tr>
			</tbody>
		</table>
	</div>
	
	
	<div class="table-responsive">
		<table class="table table-bordered">
			<tbody><tr>
			<th>Type Description </th>
			<th>Type value </th>
			</tr>
			<tr>
			<td>Double</td>
			<td>1</td>
			</tr>
			<tr>
			<td>String</td>
			<td>2</td>
			</tr>
			<tr>
			<td>Object</td>
			<td>3</td>
			</tr>
			<tr>
			<td>Array</td>
			<td>4</td>
			</tr>
			<tr>
			<td>Binary data </td>
			<td>5</td>
			</tr>
			<tr>
			<td>Object id </td>
			<td>7</td>
			</tr>
			<tr>
			<td>Boolean</td>
			<td>8</td>
			</tr>
			<tr>
			<td>Date</td>
			<td>9</td>
			</tr>
			<tr>
			<td>Null</td>
			<td>10</td>
			</tr>
			<tr>
			<td>Regular expression </td>
			<td>11</td>
			</tr>
			<tr>
			<td>JavaScript code </td>
			<td>13</td>
			</tr>
			<tr>
			<td>Symbol</td>
			<td>14</td>
			</tr>
			<tr>
			<td>JavaScript code with scope </td>
			<td>15</td>
			</tr>
			<tr>
			<td>32-bit integer </td>
			<td>16</td>
			</tr>
			<tr>
			<td>Timestamp</td>
			<td>17</td>
			</tr>
			<tr>
			<td>64-bit integer </td>
			<td>18</td>
			</tr>
			<tr>
			<td>Min key </td>
			<td>255</td>
			</tr>
			<tr>
			<td>Max key </td>
			<td>127</td>
			</tr>
			</tbody></table>
	</div>
	
	
	<p>
		Comparison Query Operators:
			$gt : greater than
				db.testable.find( {age : {$gt : 22}} ).pretty();
				select * from testtable where age > 22;
			$lt : less than
				db.testtable.find( {age : {$lt : 24, $gt : 17}} ).pretty();
				select * from testtable where age < 24 and age > 17;
			$gte : greater than or equal to
			$lte : less than or equal to
			$ne : not equal
			$in : contained within
				db.testtable.find( {"age" : {$in : [19,20,22,25]}} );
				select * from testtable where age in (19,20,22,25);
			$nin : not within
		Logical QUery Operators
			$and :
				db.student.find( {$and:[
					{"sex":"Male"},
					{"grd_point":{ $gte: 31 }},
					{"class":"VI"}]} ).pretty();
				select * from students where sex="male" and grd_point>=31 and class="vi";
			$not : 
			$or :
			$nor :
		Element Query Operators
			$exists :
			$type :
				db.testtable.find( {"extra.friends" : {$type : 3}} ).pretty()
		Evaluation Query Operators
			$mod :
			$regex : 
			$where :
		Array Query Operators
			$all :
			$elemMatch :
				db.table1.find( { "description": { $elemMatch: { "agegroup" : "3-5","price" : 5}}}).pretty();
			$size :
			
		Field Update Operators
			$inc : increment
				db.items.update( { "item_id": "I001" }, { $inc: { "tax%": 2,"mrp":-2 } }, { multi: true } );
			$rename : change name
			$set :
			$setOnInsert :
			$unset : 
		Array Update Operator
			$addToSet : 
				{ "_id" : 1, "sem" : 1, "achieve" : [  70,  87,  90 ] }
				db.student.update( { "sem": 1}, { $addToSet: { "achieve": 92 } } );
			$pop : db.collection.update( {field: value }, { $pop: { field: [1 | -1] } } );
			
			$pull : 
			$pullAll :
			$push :
	
	<p>



		

		
		
	</p>
		

</div>


