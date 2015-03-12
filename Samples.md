## Use connection string to initiate a database context
A dd a connection string into the app.config or web.config file of your application. For instance: 

```c#
<connectionStrings>
    <add name="folke" providerName="MySql.Data.MySqlClient" connectionString="Server=localhost;Database=folke;Uid=folke;Pwd=test;" />
  </connectionStrings>
```
Then in your code create a database context object (called ```_session``` below) through a database driver. We use MySql in the example below:
```c#
var session = new FolkeConnection(new MySqlDriver(), ConfigurationManager.ConnectionStrings["folke"].ConnectionString);
FolkeConnection session = new FolkeConnection(driver);
```
```_session``` is now your database context object.

## Update the database schema

Simply point to any class in your assembly and the ORM will automatically build the tables of every class in the assembly. For instance, if you use Folke.AspNet.Identity you simply need the code below:
```c#
session.UpdateSchema(typeof(RoleUser).Assembly);
```
Any other class of the namespace would have the same effect.

## Saving objects in the data base

It's very easy to save objects to the database. Since the database context is Disposable it's recommended to proceed in a ```using()``` statement to make sure the session is automatically disposed when done. Let's create a "Ian Banks" author.
```c#
using(var transation = session.BeginTransaction()){
	try{
		Author author = new Author();
		author.FirstName = "Ian";
		author.LastName = "Banks";
		session.Save(author);
		transaction.Commit();
		}
	catch(exception ex){
		throw Exception(ex.InnerMessage);
		transaction.Rollback();
		}
	}
```
## Selecting database entries

Folke.Orm will return an object of the specified class with the provided ```id```. For instance for a "Book" object:
```c#
Book myBook = session.Get<Book>(id);
```
The ```Get()``` method will throw an error if the id doesn't exist. If you need a null to be returned, use ```Load()```:
```c#
Book myBook = session.Load<Book>(id);
```
You can of course send more complex queries with WHERE or JOIN clauses. Let's return all the books from Ian Banks that we created before.
```c#
List books = session.QueryOver<Book>()
			.Where(x => x.Author == author)
			.List();
					
	foreach(Book book in books){
		console.WriteLine(book.Title);
	}
```