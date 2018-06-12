# Generalizing the Template Model

With proposal 2 working well, the next step is to rewrite it in general terms. This will allow me (or other GitHub users) to reuse the eventual class library for other purposes, e.g. other games or other tools. While it requires a bit of thought, it will make the final solution much more elegant and useful in the long term.

## Template metadata

Perhaps the main concern is template metadata. `TemplateModel.create()` accepts specific template metadata as a parameter, partly because the prototype lacks a `Template` class. This was for simplicity: a simple list coupled with the `template_groups.tech_level()` method in `template_groups.py` was the fastest way to represent templates. A more general solution needs to accept more general metadata. Like in the prototype, there also must be a standard method to combine the metadata of multiple templates into one metadata object. Finally, there needs to be a standard way to check metadata further down the call chain of `TemplateModel.create()`. My solution, in roughly C#-like notation, is below. (My C# is rusty as of this writing - hence the "roughly C#-like notation.")

## General Base Classes

<pre>
// An interface requiring a combine method to take multiple metadata and combine them into one, resultant object.
// This will come in handy for the generalized version of TemplateModel, EquivalenceSequence.
public interface IMetadata<MetadataType>
{
    public static abstract MetadataType CombineMetadata(params MetadataType[] metadata);
}

// The generalized base class for Template.
public class ObjectSequence<ObjectType, MetadataType> where MetadataType : IObjectSequence<MetadataType>
{
    // Some type of idiomatic list of type ObjectType, possibly as a get-only property

    public ObjectSequence(ObjectType[] objects); // Derived classes may pass in a MetadataType, too.
}

// The generalized base class for UnitClass.
public abstract class EquivalenceClass<KeyType, ItemType, MetadataType> where MetadataType : IMetadata
{
    private Dictionary<KeyType, ItemType> Items;
    public ItemTime this[KeyType key] { ... } // Indexer into Items

    // Concrete classes will have to define what it means for a set of inputs to match.
    public abstract bool Matches(ItemType[] items, MetadataType metadata);
}

// The generalized base class for ClassBuildOrder.

</pre>

## Specialized subclasses

<pre>
// Similar to proposal2prototype.unit.Unit - SC as in SupCom.
public class SCUnit
{
    public string Name { get; set; }
    public string Uid { get; set; }
    public int TechLevel { get; set; }
    // Like in the prototype, I want to avoid compile-time constants like enums. So I'll
    // tentatively use a char for Faction, and maybe I'll use something more idiomatic in practice.
    public char Faction { get; set; }
}

// Similar to proposal2prototype.buildorder.BuildOrder
public class BuildOrder
{
    public SCUnit Unit { get; set; }
    public int X { get; set; }
    public int Y { get; set; }
}

// Class to encapsulate the metadata for a Template and define the method to combine multiple templates'
// metadata into one for passage into EquivalenceClasses.
public class TemplateMetadata : IMetadata<TemplateMetadata>
{
    public static TemplateMetadata CombineMetadata(params TemplateMetadata[] metadata)
    {
        // Roughly the same code as proposal2prototype.template_groups.tech_level()
    }

    public TemplateMetadata(BuildOrder[] BuildOrder)
    {
        // Set TechLevel.
    }

    public TechLevel 
    {
        // Private setter: Iterate over units, calculating the required tech level. Store this.
        // Public getter: return stored value.
    }
}

public class Template : ObjectSequence<BuildOrder, TemplateMetadata>
{
    public Template(BuildOrder[] orders)
    {
        // Set metadata object.
    }

    public TemplateMetadata Metadata
    {
        // Set: instantiate and store.
        // Get: return stored object.
    }

    // Some idiomatic way to get the i-th order from the template, or perhaps an iterator.
}

public class UnitClass : EquivalenceClass<string, SCUnit, TemplateMetadata>
{
    private int TechLevel()
    {
        // Same as proposal2prototype.unitclass.UnitClass.tech_level()
    }

    public bool Matches(SCUnit[] units, TemplateMetadata metadata)
    {
        // Same as proposal2prototype.unitclass.UnitClass.matches()
    }
}
</pre>

_To be completed..._