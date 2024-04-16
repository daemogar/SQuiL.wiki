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
Declare @Return_IsStudent bit = 0;
Use BIWarehouse;
```
Workaround:
```sql
Declare @Return_IsStudent bit;
Use BIWarehouse;
Set @Return_IsStudent = 0;
```
