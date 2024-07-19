# Future Development

## Review
* Evaluate the DEBUG and ASOFDATE object and implemenation
* **_Done_** ~~Add support for DEBUG and ASOFDATE as principle parameters~~
* **_Done_** ~~Add debug settings object for setting the DEBUG and ASOFDATE automatically~~

## Critical
* Support different connection types (ie: SAConnection from the iAnywhere library)
* Modify input parameters to use user-defined table types

## Bugs
* Fix GetSignature in generated code not reading the size for some DB types
* Fix insert into where sometimes the properties are not listed and should be

## Necessary
* Add check for permissions against each database and operation that is being performed (SELECT, UPDATE, DELETE, CREATE)
* Add exception handling to the the Process methods

## Enhancement
* Add configuration to overrides generated method and return mock data.
* Add support for in/out objects and tables (used for when the same data can be an input and output, aka update query)
* Add support for marking some properties on an in/out object or table as param only or return only
* Support for date and time SQL types that result into DateOnly and TimeOnly respectively in C#

## Future Ideas
* Support for SQLite
* Property renaming
* Devise a way to merge SQL files at generation time
* Support default return values
* Support parameterless requests
* Enhance query parsing and tokenizer to evaluate the entire file

## Completed
* **_Done_** ~~Remove table type name injection for table signature mapping~~
* **_Done_** ~~Add warning when there is no AdditionalFiles reference in the csproj file or SQL files~~
* **_Done_** ~~Private properties~~
* **_Done_** ~~Nullable properties~~
* **_Done_** ~~DataContext methods protected by default~~
* **_Done_** ~~Properties are classes~~
* **_Done_** ~~Make process methods protected unless implementing a partial method~~
* **_Done_** ~~Add support for periods in the database name~~
* **_Done_** ~~Add default base context constructor that takes the IConfiguration and passes it to the base class~~

## Modify input parameters to use user-defined table types

Replace <tablename> in the example below with the name of the table as the developer defined it in the SQuiL file.

```sql
If Type_ID('[SQuiLTypes.<tablename>]') Is Not Null Begin
	DROP Type [SQuiLTypes.<tablename>];
End;

CREATE TYPE [SQuiLTypes.<tablename>] AS TABLE(
	ID int,
	Name varchar(100),
	Age int,
	PRIMARY KEY (ID)
);
```

## Support default return values

Setting a value in the @Return portion gets removed when the query is generated in code.

Support This:
```sql
Declare @Return_IsStudent bit = 0; -- This should represent a non-nullable value that is set by the default
Use BIWarehouse;
```
Workaround:
```sql
Declare @Return_IsStudent bit = 0; -- This is needed so the value is not nullable.
Use BIWarehouse;
Set @Return_IsStudent = IsNull(@Return_IsStudent, 0); -- This is the workaround to have a default value.
```

## Properties are classes

**_Done_**

The reasoning for this feature is that all parameters are strongly typed. When creating overloads 
on the object, they can then be guaranteed to be of the expected type if the generator moves them 
around because of some other change in a related script somewhere. Implicit and explicit converters 
are added to the classes so that the value can continue to be used as the underlying type.

Given the following input and output parameters:
```sql
Declare @Param_StudentID int;
Declare @Param_Student table(StudentID int, Age int);
Declare @Returns_Participation table(StudentID int, StudentName varchar(100));
```
Results in the following C# definitions:
```cs
public record StudentID(int Value)
{
	public static implicit operator int(StudentID id) => id.Value;
	public static implicit operator StudentID(int value) => new(value);
	public override string ToString() => Value.ToString();
}

public record Age(int Value)
{
	... similar to StudentID ...
}

public record StudentName(string Value)
{	
	public static implicit operator string(StudentAge id) => id.Value;
	public static implicit operator StudentName(string value) => new(value);
	public override string ToString() => Value;
}

public record StudentObject(StudentID StudentID, Age Age);

public record ParticipationTable(StudentID StudentID, StudentName StudentName);

public record Request
{
	public StudentID StudentID { get; init; }
	public StudentObject Student { get; init; }
}

public record Response
{
	public List<ParticipationTable> Participation { get; init; }
}
```

## Remove table type name injection for table signature mapping

**_Done_**

Developer writes this:
```sql
Declare @Returns_Students table([StudentID] int, StudentName varchar(200), [StudentAge] int);
```

Generator modifies to this:
```sql
Declare @Returns_Students table(
	[__SQuiL__Table__Type__Params_Students__] varchar(max) default('Params_Students'),
	[StudentID] int,
	[StudentName] varchar(200),
	[StudentAge] int);
```
And then uses it in the DataContext to match into an Object or Table:
```cs
...
var tableTag = reader.GetName(0);
if(tableTag.StartsWith("__SQuiL__Table__Type__"))
{
	switch (tableTag)
	{
		case "__SQuiL__Table__Type__Params_Students__":
		...
```

Suggestion to leave the table in the Developer query alone (no injection) and use the properties (name and type in alphabetical order) as signature:
```cs
...
var tableTag = GetSignature(reader);
switch (tableTag)
{
	case "StudentAge:int|StudentID:int|StudentName:varchar(200)":
	...
```

The GetSigature extension method on the SqlDataReader object would be something like:
```cs
// loop through each property and build a pipe delimited list of properties and types 
// separated by a colon and prepended by the table name and pipe.
```

## Make process methods private unless implementing a partial method

**DONE**

This allows for the method to be public, protected, or internal. If the response should be directly returned this would allow the developer expose the generated process.

