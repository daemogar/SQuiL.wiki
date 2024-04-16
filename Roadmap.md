# Future Development
* Support default return values (Setting a value in the @Return portion gets removed when the query is generated in code).
* Support for date and time SQL types
* Property renaming
* Private properties
* Nullable properties
* Support parameterless requests
* DataContext methods protected by default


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
