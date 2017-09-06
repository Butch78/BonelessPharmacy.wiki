## The Backend

ASP.NET MVC is as the name implies an MVC framework and
this design choice is heavily enforced when developing with
the framework. 

The good thing is that unlike other frameworks such as Rails where
models are an [awkward, entirely new concept to learn](http://guides.rubyonrails.org/active_model_basics.html) 
ASP.NET treats them as just another C# class with some data attributes. Take the `Measurement` model for example;

```csharp
/// <summary>
/// A measurement used by SalesItem to normalize the process
/// of defining how a medicine is contained and measured.
/// </summary>
public class Measurement
{
    [Key]
    /// <summary>
    /// The primary key of the Measurement
    /// </summary>
    /// <returns></returns>
    public int Id { get; set; }

    [Required]
    /// <summary>
    /// The suffix that will be appended to the sales item
    /// when this measurement is applied
    /// </summary>
    /// <returns></returns>
    public string Suffix { get; set; }

    /// <summary>
    /// A description of the Measurement
    /// </summary>
    /// <returns></returns>
    public string Description { get; set; }
}
```

As you can see, stripping back documentation and
attributes, this is nothing more than a C# class
with properties. Each of the properties in the class
can be thought of as a column in the database, the output 
of an Entity Framework migration of this class resulting
in the following database table structure (in MYSQL);


Column Name | Data Type | Constraints
---------|----------|-----------
Id | INTEGER | PRIMARY KEY
Suffix | VARCHAR | REQUIRED
Description | VARCHAR |

The constraints applied to these fields are applied
by the attributes (eg `[Required]` and `[Key]`), there
are a range of [these and they are well documented.](http://www.learnentityframeworkcore.com/configuration/data-annotation-attributes)

## The Frontend

Whilst JavaScript as a language has an incredibly loose type system, TypeScript is built off a typed foundation.

It is recommended that for every model we define in the 
backend of the solution, we define it in the front end 
too.

The best way to nicely do this with TypeScript is through
an `interface`. Interfaces in TypeScript are similar to
in C#, however we can use JavaScript's loose typing to our advantage and apply TypeScript interfaces to any 
object.

The `Measurement` model for example, would look like so:

```ts
interface Measurement
{
    /**
     * The primary key of the Measurement
     */
    id: number;

    /**
     * The suffix that will be appended to the sales item
     * when this measurement is applied
     */
    suffix: string;

    /**
     * A description of the Measurement
     */
    description: string;    
}
```

If we wanted to cast an object as a `Measurement`, we 
funnily enough use the `as` keyword:

```ts
let measureMent = data as Measurement;
```