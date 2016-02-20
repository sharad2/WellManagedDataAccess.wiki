*WellManagedDataAccess* class library builds on ODP.NET Managed Driver Oracle.ManagedDataAccess. It provides strongly typed functions for creating parameters and defining columns of a SELECT query. In your application you can use both WellManagedDataAccess and Oracle.ManagedDataAccess so you do not have to choose between one or the other.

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

So instead of creating a parameter like this in ODP.NET:



