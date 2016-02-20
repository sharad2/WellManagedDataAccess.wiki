*WellManagedDataAccess* class library builds on ODP.NET Managed Driver Oracle.ManagedDataAccess. It provides strongly typed functions for creating parameters and defining columns of a SELECT query. In your application you can use both WellManagedDataAccess and Oracle.ManagedDataAccess so you do not have to choose between one or the other.

## Features ##

1. Very easy to write SELECT queries and fill up the results in list of application objects.

		const string QUERY = @"
				SELECT employee_id, first_name, last_name
				  FROM employees
			WHERE last_name LIKE :last_name || '%'";
	
	    var cmd = HOracleCommand.Create(QUERY, row => new Employee
	    {
	        EmployeeId = row.GetInteger("employee_id") ?? 0,
	        FirstName = row.GetString("first_name"),
			LastName = row.GetString("last_name")
	    }).Parameter("last_name", myPattern);
	
	    using (var conn = new HOracleConnection(
			"User Id=scott; Password=tiger; Data Source=localhost/dcmsprd1"))
	    {
	        return conn.ExecuteReader(cmd);
	    }

1. Visual Studio Intellisense helps you in deciding what kind of parameters you can add depending on the type of query you are executing. For example, you will not be able to add out parameters to SELECT queries.

1. Very suitable for implementing multi tier applications which use the [repository pattern](https://msdn.microsoft.com/en-us/library/ff649690.aspx?f=255&MSPPError=-2147217396). You can implement functions which receive and return application objects. All database implementation details can stay encapsulated within the repository class.

1. Hand crafted diagnostic messages. For common mistakes, you do not need to do deep debugging to figure out what went wrong.

1. Array Binding simplified. Array binding is a major performance enhancement technique. You can easily take advantage of this ODP.NET feature by using simple WellManagedDataAccess functions.

1. Query Tweaking. You can tweak query text based on the parameter values which are bound to the query. This seemingly innocuous feature is very useful and you will find that it makes your code much more readable and maintainable.

1. You can always use ODP.NET API directly if you want to use some specialized functionality. WellManagedDataAccess does not make you choose between one or the other.

1. Support for Proxy User. In web applications, using the Oracle Proxy user is a significant performance boost. You create the connection as a proxy user and then set the current user as the logged in user. This allows the same connection to be used for multiple users. In connection pooling scenarios, this can dramatically reduce the number of open connections you will need to maintain in the pool. With WellManagedDataAccess you can take advantage of this feature almost automatically.

1. Query tracing. You have the ability to log every query executed by your application to any logging destination. This can be very helpful in analyzing which queries are used most often.


## Strongly Typed Commands ##

There are three types of `WCommand`s available, one each for SELECT queries, Non queries and for array binding non queries. You create a command by using one of the overloads of the static `WCommand.Create()` function.

- SELECT command

		var cmd = WCommand.Create("select col1, col2 from t", row => new
		{
		    MyString = row.GetString("col1"),
		    MyInt = row.GetInteger("col2")
		});

The second parameter to this function defines the lambda expression which converts each database row to a strongly typed instance. As this class diagram shows, you add parameters using the `Parameter()` function, but there is no way to enter out parameters because they do not make sense for SELECT queries.

[[Images/WCommandTClassDiagram.png|alt=Class Diagram for WCommandT]]

- Non Queries. You simply specify the query as the parameter to the `Create()` function.

		var cmd = WCommand.Create("delete from t");

[[Images/WNonQueryCommand.png|alt=Class Diagram for WNonQueryCommand]]

In addition to parameters, the non query command enables you to create out parameters and associative array parameters. You can also create ref cursor parameters.

- Array binding. Array binding is a powerful performance enhancement feature for non queries. You create an array binding command by passing the the array bind size to `Create()`.

        var cmd = WCommand.Create("delete from t where id = :id", 10);

[[Images/WArrayBindCommand.png|alt=Class Diagram for WArrayBindCommand]]

For an array bind command, you can create input and output parameters. The values must be specified as arrays whose size is at least equal to the array bind size. You cannot create associative array parameters or ref cursor parameters.


