# Generalizing the Template Model

With proposal 2 working well, the next step is to rewrite it in general terms. This will allow me (or other GitHub users) to reuse the eventual class library for other purposes, e.g. other games or other tools. While it requires a bit of thought, it will make the final solution much more elegant and useful in the long term.

# Template metadata

Perhaps the main concern is template metadata. `TemplateModel.create()` accepts specific template metadata as a parameter, partly because the prototype lacks a `Template` class. This was for simplicity: a simple list coupled with the `template_groups.tech_level()` method in `template_groups.py` was the fastest way to represent templates. A more general solution needs to accept more general metadata. Like in the prototype, there also must be a standard method to combine the metadata of multiple templates into one metadata object. Finally, there needs to be a standard way to check metadata further down the call chain of `TemplateModel.create()`. In C#-like notation, my solution is roughly:

<pre>
public interface IObjectSequence<MetadataType>
{
    public static MetadataType CombineMetadata(params MetadataType[] metadata);
}

public abstract class ObjectSequence<ObjectType, MetadataType> : IObjectSequence<MetadataType>
{
    // Concrete derived classes will need to define CombineMetadata method

    // Some type of idiomatic list of type ObjectType, possibly as a get-only property

    public ObjectSequence(ObjectType[] objects); // Derived classes may pass in a MetadataType, too.
}


</pre>