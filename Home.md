*WellManagedDataAccess* class library builds on ODP.NET Managed Driver Oracle.ManagedDataAccess. It provides strongly typed functions for creating parameters and defining columns of a SELECT query. In your application you can use both WellManagedDataAccess and Oracle.ManagedDataAccess so you do not have to choose between one or the other.

There are three types of `OracleCommand`s available. 


1. `WCommand<T>` for SELECT queries. `T` represents the type which stores values retrieved by each row.

[[Images/WCommandTClassDiagram.png|alt=Class Diagram]]







So instead of creating a parameter like this in ODP.NET:

	cmd.Parameters.Add("paramEname", OracleDbType.Varchar2, 
      "Client", ParameterDirection.Input);

You will create a parameter like this in WellManagedDataAccess

	cmd.Parameter("paramEname", "Client");

The type of the parameter is deduced from the datatype of the value which is `"Client"` in this example.



