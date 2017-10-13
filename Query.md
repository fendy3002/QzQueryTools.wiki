# [[Wiki|Home]]/Query

Query are configuration file consist of sql queries and other information needed to be executed. The files are located at folder `./config/queries`. 

<a name="link"></a>
## Link file

If somehow you want to place the queries in other folder, for example when you put your queries in other repository, you can create a file with `.link` extension to include that folder and content. The `.link` file's content is the folder location.

For example, a `Employees.link` file. The file has content `/var/queries/employees`. So the folder `/var/queries/employees` will be included as queries.

<a name="file"></a>

## Query file

Query file doesn't need any specific extension, but `.sql` is recommended since IDE will do query highlights for `.sql` file. 

Query file will be read as xml format. The query file consist of 2 parts, the head and queries.

<a name="file_head"></a>

### Query file > Head

Head section is written in JSON format, encapsulated in `<head></head>` tag. For example:

```
<head>{
	description: "Select list of employees",
	params: {
		"name" : "varchar",
		"id" : "int",
		"list" : "%"
	},
	availableTo: ["mysql"]
}</head>
```

The head section consist of following parameters:

- description

  Describe what this query is about.

- params

  JSON object. Key-value parameters that will be used in query. See [[query params|Query-Params]] for more info.

- layout
  Result layout presented in JSON format. See [[query layout|Query-Layout]] for more info.

- availableTo

  Array of strings. Limit the query availability to specific drivers. Currently limited to mysql.

- canWatch
  
	Set whether the query can be watched periodically or not.

<a name="file_queries"></a>

### Query file > Queries

The queries section consist of sql queries that you want the result to be displayed. Each query result is presented in `<Q></Q>` tag, with `i` and `label` as attribute. For example:

```
<Q i="1" label="SELECT 1">
SELECT 1 as `col1` UNION ALL
SELECT 2 as `col1`;
</Q>

<Q i="2" label="SELECT 2">
SELECT @id as `col2`;
</Q>

<Q i="3" label="SELECT 3">
SET @newName = CONCAT(@name, ' Skywalker');
SELECT @name as `col3`, @newName as `newName`;
</Q>
```

The Q tag attributes are:

- i

  Index and order which query will be displayed in top-to-bottom format. The value will also be used in [[query layout|Query-Layout]].

- label

  Query label, will be used as table title, or as caption in several [[query layout|Query-Layout]] model.

The parameter `name` defined in head will be used in sql query as `@name` parameter.