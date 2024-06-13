<h1>CleanCore Domain Base Entities Documentation</h1>

<p>Welcome to the documentation of the CleanCore Domain Base Entities, a cornerstone in the Domain-Driven Design (DDD) architecture. These abstract classes are designed to provide a common structure and essential functionalities to all domain entities, promoting consistency, maintainability, and scalability in applications.</p>

<h2>BaseEntity: The Foundation</h2>

<p>The <code>BaseEntity</code> class represents the foundational entity from which all other domain entities should inherit. It provides common functionalities such as domain event management, audit information, and soft deletion.</p>

<h3>Domain Event Management</h3>

<p>Domain events are used to implement communication between entities in a loosely coupled manner. The <code>BaseEntity</code> includes a list of domain events that can be added or removed by derived entities.</p>

<pre>
<code>public void AddDomainEvent(BaseEntityEvent domainEvent)
{
    _domainEvents.Add(domainEvent);
}

public void RemoveDomainEvent(BaseEntityEvent domainEvent)
{
    _domainEvents.Remove(domainEvent);
}
</code>
</pre>

<h3>Audit Information and Soft Delete</h3>

<p>Audit information such as <code>CreatedAt</code>, <code>CreatedBy</code>, <code>LastModifiedAt</code>, <code>LastModifiedBy</code>, <code>DeletedAt</code>, and <code>DeletedBy</code> are essential for tracking changes to entities. Soft deletion is implemented via the <code>IsDeleted</code> property, indicating whether an entity has been marked as deleted without physically removing it from the database.</p>

<pre>
<code>public virtual void Deleted(string? by = "system", DateTimeOffset? when = null)
{
    DeletedAt = when ?? DateTimeOffset.Now;
    DeletedBy = by;
}
</code>
</pre>

<h2>BaseEntity&lt;TId, TEntity, TDto&gt;: Generic Extension</h2>

<p>The <code>BaseEntity&lt;TId, TEntity, TDto&gt;</code> class extends <code>BaseEntity</code> by introducing support for generic type identifiers, validation, and DTO mapping.</p>

<h3>Validation</h3>

<p>Entity validation is crucial for maintaining domain integrity. <code>BaseEntity&lt;TId, TEntity, TDto&gt;</code> requires derived classes to implement the <code>Validate</code> method, which should return a result indicating whether the entity is in a valid state.</p>

<pre>
<code>public abstract ErrorOr&lt;TEntity&gt; Validate();
</code>
</pre>

<h3>DTO Mapping</h3>

<p>Mapping between entities and DTOs (Data Transfer Objects) is a common practice in DDD for transferring data between application layers. <code>BaseEntity&lt;TId, TEntity, TDto&gt;</code> facilitates this mapping by providing an abstract method <code>ToDto</code> that must be implemented by derived entities.</p>

<pre>
<code>public abstract TDto ToDto();
</code>
</pre>

<h2>BaseEntityAndDto&lt;TId, TEntity&gt;: Merging Entity and DTO</h2>

<p>The <code>BaseEntityAndDto&lt;TId, TEntity&gt;</code> class represents an innovation in design, combining entity and DTO into a single class. This approach reduces code duplication and simplifies the mapping between entities and DTOs.</p>

<h3>Usage Example</h3>

<p>Suppose we have a <code>User</code> entity that inherits from <code>BaseEntityAndDto&lt;int, User&gt;</code> and we want to update the user's information and generate a DTO for data transfer.</p>

<pre>
<code>public class User : BaseEntityAndDto&lt;int, User&gt;
{
    public string Name { get; set; }

    public override User ToDto()
    {
        return this;
    }

    public override ErrorOr&lt;User&gt; Validate()
    {
        if (string.IsNullOrEmpty(Name))
        {
            return Error.Validation(description: "Name is required.");
        }

        return this;
    }
}
</code>
</pre>

<h2>Conclusion</h2>

<p>The CleanCore Domain Base Entities offer a solid foundation for building applications following DDD principles. They provide common functionalities and promote consistent design practices, facilitating the development of expressive and maintainable domain models. The use of generic base classes and the merging of entities and DTOs further simplify domain entity management, making the code cleaner and less prone to errors.</p>
