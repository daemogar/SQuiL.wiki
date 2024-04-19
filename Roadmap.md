# Future Development
* Support default return values (Setting a value in the @Return portion gets removed when the query is generated in code).
* Support for date and time SQL types
* Property renaming
* Private properties
* Nullable properties
* Support parameterless requests
* DataContext methods protected by default
* Properties are classes


## Support default return values

Support This:
```sql
Declare @Return_IsStudent bit = 0; -- This should represent a non-nullable value that is set by the default
Use BIWarehouse;
```
Workaround:
```sql
Declare @Return_IsStudent bit = 0; -- This is needed so the value is not nullable.
Use BIWarehouse;
Set @Return_IsStudent = 0; -- This is the workaround to have a default value.
```


## Properties are classes

The reasoning for this feature is that all parameters are strongly typed. When creating overloads 
on the object, they can then be guaranteed to be of the expected type if the generator moves them 
around because of some other change in a related script somewhere.

Given the following input and output parameters:
```sql
Declare @Param_StudentID int;
Declare @Returns_Participation table(StudentID int, StudentName varchar(100));
```
Should result in the following C# definitions:
```cs
public record StudentID(int Value);

public record StudentName(string Value);

public record ParticipationTable(StudentID StudentID, StudentName StudentName);

public record Request
{
	public StudentID { get; init; }
}

public record Response
{
	public List<ParticipationTable> Participation { get; init; }
}
```











