# Generalizing the Template Model

With proposal 2 working well, the next step is to rewrite it in general terms. This will allow me (or other GitHub users) to reuse the eventual class library for other purposes, e.g. other games or other tools. While it requires a bit of thought, it will make the final solution much more elegant and useful in the long term.

## Template metadata

Perhaps the main concern is template metadata. `TemplateModel.create()` accepts specific template metadata as a parameter, partly because the prototype lacks a `Template` class. This was for simplicity: a simple list coupled with the `template_groups.tech_level()` method in `template_groups.py` was the fastest way to represent templates. A more general solution needs to accept more general metadata. Like in the prototype, there also must be a standard method to combine the metadata of multiple templates into one metadata object. Finally, there needs to be a standard way to check metadata further down the call chain of `TemplateModel.create()`. My solution, in roughly C#-like notation, is below. (My C# is rusty as of this writing - hence the "roughly C#-like notation.")

## General Base Classes

<pre>
// An interface requiring a combine method to take multiple metadata and combine them into one, resultant object.
// This will come in handy for the generalized version of TemplateModel, EquivalenceSequence.
public interface IMetadata&lt;MetadataType&gt;
{
    public static abstract MetadataType CombineMetadata(params MetadataType[] metadata);
}

// The generalized base class for Template.
public class ObjectSequence&lt;ObjectType, MetadataType&gt; where MetadataType : IObjectSequence&lt;MetadataType&gt;
{
    // Some type of idiomatic list of type ObjectType, possibly as a get-only property

    public ObjectSequence(ObjectType[] objects); // Derived classes may pass in a MetadataType, too.
}

// The generalized base class for UnitClass.
public abstract class EquivalenceClass&lt;KeyType, ItemType, MetadataType&gt; where MetadataType : IMetadata
{
    private Dictionary&lt;KeyType, ItemType&gt; Items;
    public ItemTime this[KeyType key] { ... } // Indexer into Items

    // Concrete classes will have to define what it means for a set of inputs to match.
    public abstract bool Matches(ItemType[] items, MetadataType metadata);
}

// The generalized base class for ClassBuildOrder.
// Note: Since EquivalenceClass is a generic type, I need to research C# inheritance and generics.
// I know C# can do some interesting and funky things, and I don't yet know whether I need to include
// EquivalenceClass's types in Equivalence's types and force-close the EquivalenceClass-derived class.
// I'm also specifying ECType where ECType : EquivalenceClass in the hope that this will help keep users
// from having to downcast constantly and enforce compile-time type safety with more confidence.
// If this turns out to be a mistake, I'll rip it out and simply use EquivalenceClass.
public interface IEquivalence&lt;ECType, InputType, MetadataType&gt; where ECType : EquivalenceClass, MetadataType : IMetadata
{
    // Accepts an object of an EquivalenceClass-derived type, a set of arbitrary inputs, and a single
    // metadata object. Implementing classes will do any customized processing they may need to do,
    // then presumably pass some set of inputs, alongside the metadata object, to ECType.matches()
    // to check compatibility. If it's compatible, implementing classes will create and return an
    // IEquivalence object pertaining to this specific set of inputs.
    // (Open question: is there a better way to formalize this? It feels like there is/should be.)
    public static Equivalence&lt;ECType, InputType, MetadataType&gt;
            Create(ECType eClass, InputType[] inputs, MetadataType metadata);
}

// Now for TemplateModel's generalized base class. This is the payoff for all this generalized wiring:
// if you can use the available hooks (e.g. IEquivalence.Create()) and inheritance to solve your problem,
// then this class will do the "hard" work of running through the EquivalenceClass list to turn a group of
// ObjectSequences into a list of IEquivalences.
// Like above, I don't yet know whether I need to specify/force closure of EquivalenceClass and ObjectSequence.
// The same note about ECtype above also applies here to ECType and OSType.
public class EquivalenceSequence&lt;ECType, OSType, EType&gt; where ECType : EquivalenceClass, OSType : ObjectSequence, EType : IEquivalence
{
    public static EquivalenceSequence&lt;...&gt; Create(List&lt;ECType&gt; eClasses, OSType[] sequences)
    {
        // Similar logic to  proposal2prototype.templatemodel.TemplateModel.create()
        // Rather than take a tech_level, which is a hard-coded hack, instead use the CombineMetadata
        // method of the sequences' metadatas' class. For performance or convenience, I may add this 
        // as a type parameter for the EquivalenceSequence class rather than using reflection.
    }

    // Some kind of publicly-visible List&lt;EType&gt;, ideally read-only from the outside
    // Note: this will connect with output code, which isn't designed yet.
}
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
public class TemplateMetadata : IMetadata&lt;TemplateMetadata&gt;
{
    public static TemplateMetadata CombineMetadata(params TemplateMetadata[] metadata)
    {
        // Roughly the same code as proposal2prototype.template_groups.tech_level()
    }

    public TemplateMetadata(BuildOrder[] BuildOrder)
    {
        // Set TechLevel.
    }

    public int TechLevel 
    {
        // Set with a private method: iterate over units, calculating the required tech level. Store this.
        // Public getter: return stored value.
    }
}

public class Template : ObjectSequence&lt;BuildOrder, TemplateMetadata&gt;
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

public class UnitClass : EquivalenceClass&lt;string, SCUnit, TemplateMetadata&gt;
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

public class ClassBuildOrder : IEquivalence&lt;UnitClass&lt;string, SCUnit, TemplateMetadata&gt;, BuildOrder, TemplateMetadata&gt;
{
    public static ClassBuildOrder Create(UnitClass&lt;string, SCUnit, TemplateMetadata&gt; unitClass, BuildOrder[] buildOrders, TemplateMetadata combinedMetadata)
    {
        // Similar logic to proposal2prototype.unitclass.UnitClass.safely_create()
    }

    private ClassBuildOrder(...) { ... } // Whatever's convenient for use by Create.

    public int X { get; private set; }
    public int Y { get; private set; }
    // Other order-specific metadata here
}
</pre>

### A Note About Generics

I don't yet know how generics and static methods interact in C#. The class architecture may change as needed to accommodate C#'s type system.

## Next steps

The next step is to revise the class architecture and, frankly, evaluate whether all of this generic work is worth the effort. If the answer is yes, then the next step is to build the classes listed here. Otherwise, the next step will be to build essentially the same classes from the Python prototype.

After this is done, I'll proceed to application architecture, including evaluating whether to use UWP or WPF (probably UWP), choosing a C# version (probably 7 or 8), and deciding whether to target the Windows Store (probably yes).