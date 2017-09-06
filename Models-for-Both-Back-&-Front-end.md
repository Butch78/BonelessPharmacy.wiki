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
