# SQuiL File Anatomy #

SQuiL files use standard SQL syntax. No new characters are introduced. This is so that a SQL file can be developed and tested using the developer's choice IDE for writing and testing SQL. Since no new syntax is added and requiring a special parser, there are some basic things to keep in mind.

1. Strong Types
1. Inputs & Outputs
1. Use [Database];
1. Objects and Tables Reuse

## 1. Strong Types ##

Strong types are simple classes that wrap the return value. This is trying to solve the issue where a method takes in two string values and then down the road the order changes because the generator is either non-deterministic or an update happens and the logic for the argument order is now different.

```cs
public static class PersonHelper
{
	public static void GetFullName(string first, string last) { ... };
}
```

Suppose the source generator generated the above class and method. An application uses this to create the full name form a first and last name. The result would be something like first name space last name. Now suppose that something happened and the signature of the method change to the below example.

```cs
public static class PersonHelper
{
	public static void GetFullName(string last, string first) { ... };
}
```

Normally, this would be considered a breaking change. However, in the world of source generators and the fact that the generator can generate code based on developer inputs, it is always probable that this can happen without the generator knowing it was not supposed to happen.

To solve this issue, all values are wrapped in a string type. Strong types are in the form of the below example.

```cs
public record PersonID(int Value)
{
	public static implicit operator int(PersonID value) => value.Value;
	public override string ToString() => Value.ToString();
}
```

This example shows the anatomy of a strong type. A strong type can always be used in the place where the expected value would have been. In the case of the example, it will always be usable as an integer. And when it is output, it will use an intelligent string conversion. A string value would just return from ToString, datetimes will format to a sortable datetime, etc.

📝 _There is no implicit conversion from the expected underlying type to the strong type. This is intentional, because it would defeat the reason for the strong type if, for example, any integer could now be a PersonID._

With strong types, if we go back to our example and replace the string with a strong type; it is now obvious what the type is and if they swapped, an compile error will keep the developer from passing invalid values.

```cs
public static class PersonHelper
{
	public static void GetFullName(PersonFirst first, PersonLast last) { ... };
}
```

## 2. Inputs ##

There are three types of inputs and outputs: Scaler, Object, and Table. Scalers are a basic value return type, Objects are single groupings of properties, and Tables are lists of similar Objects.

Inputs use the naming prefix _@Param\__ (scaler and object) or _@Params\__ (table). Outputs use the nameing prefix of _@Return\__ (scaler and object) or _@Returns\__ (table). The '_s_' is key when defining the difference between an Object and a Table.

There are three special scaler parameters and one special table (see below for more details). Anything that does not match these specifications are ignore/removed when imported (more about this in section 3).

Output parameters do not have to be returned in any order. The data reader detects the content and populates the appropriate parameters.

### Scaler ###

Scaler parameters can have one of two condtions (Optional, Required, or Required with Default Value). If a scaler is optional, then it will be nullable in C#.

During development and testing, it is neccessary to set the parameters values. Recommendation for setting values for testing is to use the Set syntax. This will automatically be removed when the SQL file is parsed and processed.

Scaler return values will be injected at the end of the script automatically. For this reason, it is advised to wrap any outputs used for viewing in development and testing.

```sql
Declare @Return_PersonID int;

Use [Database];

If @Debug = 1 Begin
	Select @Return_PersonID As [@Return_PersonID];
End;

-- The following will be injected by the generator.
Select @Return_PersonID As [@Return_PersonID];
```

```sql
Declare @Param_PersonID int;
Set @Param_PersonID = 123;
```

In the above example, the developer has set the PersonID to be 123 for testing. This allows for quick and acurate tests against the query. But when the SQL file is processed, both the Declare and Set are removed and the Request model will require the developer to set the PersonID property of the Request model.

#### Optional Scaler ####

To define an optional scaler:

```sql
-- Example Input
Declare @Param_PersonID int = null;

-- Example Output
Declare @Return_PersonID int = null;
```

This will translate in the Request and Response models as:

```cs
public PersonID? PersonID { get; set; }
```

#### Required Scaler ####

To define a required scaler:

```sql
-- Example Input
Declare @Param_PersonID int;

-- Example Output
Declare @Return_PersonID int;
```

This will translate in the Request and Response models as:

```cs
public required PersonID PersonID { get; set; }
```

#### Required Scaler with Default Value ####

📝 _Note that this does not apply to outputs._

To define a required scaler with a default value:

```sql
-- Example Input
Declare @Param_PersonID int = 123;
```

This will translate in the Request model as:

```cs
public PersonID PersonID { get; set; } = 123;
```

### Object ###

Objects are always optional. To define an Object use the table variable syntax in SQL. When developing and testing, a similar technique can be used for setting the Object by using the Insert Into syntax for tables and this will be removed automatically during generation.

⚠️ _Because of how objects are mapped, it is always possible to return more than one object. However, the generator will only take the first result and return it as a single object or null if empty._

📝 _Outputs and Object properties do not have a default values._

```sql
Declare @Param_Person table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
Insert Into @Param_Person
Select 123, 'Bob', 'Smith';
```

In the above example, the developer has set Person object to a person with a ID of 123, first name of Bob, and Last name of Smith for testing. This allows for quick and acurate tests against the query. But when the SQL file is processed, both the Declare and Insert Into are removed.

However, in the below example, the developer has set the object to have two records in the table. While this is valid SQL, it is invalid SQuiL. Nothing would break by doing this, but the expected behavior might not be desired. The generated code will only allow for one record being added to the table.

```sql
Declare @Param_Person table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
Insert Into @Param_Person Values
(123, 'Bob', 'Smith'),
(456, 'Jane', 'Doe');
```

The generated code and query files will look like the following:

📝 _The generated code will be the same for both referenced examples above._

```cs
public record Request()
{
	public bool Debug { get; set; }
	public DateTime? AsOfDate { get; set; }
	public PersonObject? Person { get; set; }
}

public record PersonObject
{
	public required PersonID PersonID { get; set; }
	public PersonFirst? PersonFirst { get; set; }
	public required PersonLast PersonLast { get; set; }
}
```

```sql
Declare @Param_Person table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
Insert Into @Param_Person Values
(@ParamPerson_0_PersonID, @ParamPerson_0_PersonFirst, @ParamPerson_0_PersonLast);
```

### Table ###

Tables are always optional. To define a Table use the table variable syntax in SQL. When developing and testing, a similar technique can be used for setting the Table by using the Insert Into syntax for tables and this will be removed automatically during generation.

📝 _Outputs and Table properties do not have a default values._

```sql
Declare @Params_People table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
Insert Into @Param_Person
(123, 'Bob', 'Smith'),
(456, 'Jane', 'Doe');
```

In the above example, the developer has set the People table to have to Person objects for testing. This allows for quick and acurate tests against the query. But when the SQL file is processed, both the Declare and Insert Into are removed. The generated code and query files for the above SQL will look like the following:

```cs
public record Request()
{
	public bool Debug { get; set; }
	public DateTime? AsOfDate { get; set; }
	public List<PeopleTable>? People { get; set; }
}

public record PeopleTable
{
	public required PersonID PersonID { get; set; }
	public PersonFirst? PersonFirst { get; set; }
	public required PersonLast PersonLast { get; set; }
}
```

📝 _Note that the Insert Into for a table has a variable number of parameters. In this case, the index will be from 1 to &lt;n&gt; and missing if the People list is empty._

```sql
Declare @Params_People table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
Insert Into @Param_Person Values
(@ParamPerson_1_PersonID, @ParamPerson_1_PersonFirst, @ParamPerson_1_PersonLast),
(@ParamPerson_2_PersonID, @ParamPerson_2_PersonFirst, @ParamPerson_2_PersonLast),
...
(@ParamPerson_<n>_PersonID, @ParamPerson_<n>_PersonFirst, @ParamPerson_<n>_PersonLast);
```

### Special Parameters ###

There are three special input parameter types and one special output parameter type. These parameters do not use the _@Param\__ or _@Params\__ prefixes.

* Debug
* AsOfDate
* EnvironmentName
* Errors

#### Debug ####

The debug parameter is used to indicate if the query should be run in debug mode. This can be used to return extra tables or trigger a rollback for a transaction.

```sql
Declare @Debug bit;
```

#### AsOfDate ####

The as of date parameter is used to indicate the date and time of when a SQL query is run. This can be useful when needing to process data as of specific date and time. Is is good practice to set the as of date to the current date and time if null. This should be done after the first Use syntax since everything before this is striped from the query when processed.

```sql
Declare @AsOfDate datetime;
Use [Database];
Set @AsOfDate = IsNull(@AsOfDate, GetDate());
```

#### EnvironmentName ####

The environment name is passed in from the appsettings.json file or environment variable. Common environment names are development and production. This is useful if the query should have different handling for each environment.

📝 _Note that EnvironmentName can be production, and Debug still true. This might be a situation when your application is running in a live environment and you have a configuration that can be turned on to do work in a debut state. ie: Employee is impersonating someone and the desire is not for them to change information about the person, setting the Debug to true, would allow for the SQL query to rollback changes, but still do the work._

```sql
Declare @EnvironmentName varchar(max) = 'Development';
```

#### Errors ####

The errors output type is used when returning errors from the SQL query. This is usually done when doing an Update, Insert, or Delete and something failed. The suggested practice is not to have the C# code catch the error, but to catch it in the SQL file and return a well formatted response. Below is a suggested model for when returning errors.

```sql
Declare @Errors table(
	...
);

Use [Database];

Begin Transaction ExampleCUD
	Try Begin

	Try End
	Catch Begin
		Insert Into @Errors Select ...
	Catch End
```

## 3. Use [Database] ##

## 4. Objects and Tables Reuse ##

the only real significate differences are the '_s_' in _@Params\__.

The source generator will attempt to match Objects and Tables from all sQuiL generated records and reuse them if possible.

```sql
Declare @Param_Person table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
```

```sql
Declare @Params_People table(
	PersonID int,
	PersonFirst varchar(50) null,
	PersonLast varchar(50)
);
```
