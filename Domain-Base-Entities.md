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

<h2>Advantages of Using Generic IDs in BaseEntity</h2>

<p>The use of generic IDs in the <code>BaseEntity&lt;TId, TEntity, TDto&gt;</code> class provides several advantages in designing and implementing domain entities in a Domain-Driven Design (DDD) architecture. This approach enhances flexibility, type safety, and compatibility across different types of data stores. Below are three examples illustrating the benefits of using generic IDs with different data types such as <code>int</code> and <code>string</code>.</p>

<h3>1. Flexibility with Different ID Types</h3>

<p>Using generic IDs allows for flexibility in choosing the type of the ID based on the requirements of the domain or the data store. For instance, a relational database might use an <code>int</code> as the primary key, while a document database might use a <code>string</code> (UUID) as the document ID.</p>

<h4>Example with an Integer ID:</h4>

<pre>
public class User : BaseIntEntity&lt;User, UserDto&gt;
{
    // User-specific properties
}
</pre>

<p>In this example, the <code>User</code> entity inherits from <code>BaseIntEntity</code>, which is a specialized version of <code>BaseEntity</code> that uses an <code>int</code> as the ID type. This is suitable for scenarios where the ID is an auto-incremented integer, commonly used in relational databases.</p>

<h4>Example with a String ID:</h4>

<pre>
public class Document : BaseEntity&lt;string, Document, DocumentDto&gt;
{
    // Document-specific properties
}
</pre>

<p>Here, the <code>Document</code> entity uses a <code>string</code> as the ID type, which can accommodate UUIDs or other string-based identifiers. This is particularly useful for document databases or scenarios where the ID is generated in a distributed system.</p>

<h3>2. Type Safety</h3>

<p>Generic IDs enforce type safety at compile time, ensuring that entities and their related operations (such as CRUD operations) use the correct type of ID. This reduces the risk of runtime errors and bugs related to ID type mismatches.</p>

<h4>Example:</h4>

<pre>
public class Order : BaseIntEntity&lt;Order, OrderDto&gt;
{
    public void AddItem(OrderItem item)
    {
        // Implementation
    }
}

public class OrderItem : BaseIntEntity&lt;OrderItem, OrderItemDto&gt;
{
    // OrderItem-specific properties
}
</pre>

<p>In this example, both <code>Order</code> and <code>OrderItem</code> entities use an <code>int</code> as their ID type. The type safety provided by generic IDs ensures that operations involving these entities are consistent with their ID types.</p>

<h3>3. Compatibility with Different Data Stores</h3>

<p>Generic IDs make the <code>BaseEntity</code> class compatible with various data stores, each of which might have different requirements or conventions for IDs. This compatibility facilitates the use of the same domain model across different types of databases without changing the entity definitions.</p>

<h4>Example with a GUID ID:</h4>

<pre>
public class Session : BaseEntity&lt;Guid, Session, SessionDto&gt;
{
    // Session-specific properties
}
</pre>

<p>In this example, the <code>Session</code> entity uses a <code>Guid</code> as the ID type, which is a common choice for distributed systems or scenarios where globally unique identifiers are required. This demonstrates the adaptability of the <code>BaseEntity</code> class to different data storage requirements.</p>

<p>In conclusion, the use of generic IDs in the <code>BaseEntity</code> class offers significant advantages in terms of flexibility, type safety, and compatibility with different data stores. These benefits contribute to a more robust and adaptable domain model in a DDD architecture.</p>

<h1>Understanding BaseEntityEvent in CleanCore.Domain</h1>
<p>In the grand tapestry of software architecture, the <code>BaseEntityEvent</code> class within the CleanCore.Domain framework emerges as a pivotal thread, weaving together the fabric of domain-driven design with the robustness of event-driven architectures. This document endeavors to unravel the intricacies of <code>BaseEntityEvent</code>, presenting a narrative that is both creatively rich and professionally detailed.</p>

<h2>The Prologue: BaseEntityEvent's Role</h2>
<p>At its core, <code>BaseEntityEvent</code> serves as the foundational class for all domain events within the CleanCore.Domain framework. It is the herald of change, notifying the system of significant occurrences within the domain entities, thereby facilitating a loosely coupled and highly cohesive system design.</p>

<h2>The Cast: Generic Parameters</h2>
<p>The <code>BaseEntityEvent</code> class is not a solitary actor but rather a versatile protagonist, capable of adapting to various roles through its generic parameters:</p>
<ul>
    <li><code>TId</code>: Represents the type of the entity's identifier, ensuring flexibility across different identification schemes.</li>
    <li><code>TEntity</code>: The entity type that the event pertains to, allowing for specific event handling.</li>
    <li><code>TDto</code>: The Data Transfer Object associated with the entity, facilitating the transfer of data across system boundaries.</li>
</ul>

<h2>The Plot: Initialization and Usage</h2>
<p>The <code>BaseEntityEvent</code> class is instantiated with a specific entity, encapsulating the event's context. This design choice ensures that each event carries with it the entity it affects, allowing event handlers to react appropriately.</p>
<pre><code>public BaseEntityEvent(Order order)
{
Entity = order;
}</code></pre>
<p>In this snippet, an order-related event is created, encapsulating the <code>Order</code> entity within the event. This allows subscribers to the event to access the order details directly from the event instance.</p>

<h2>The Climax: Integration with MediatR</h2>
<p>Integration with the MediatR library elevates <code>BaseEntityEvent</code> to a new level of significance. By implementing the <code>INotification</code> interface, <code>BaseEntityEvent</code> becomes a conduit for notifications within the MediatR pipeline, enabling a seamless and elegant way to handle domain events.</p>

<h2>The Denouement: A Symphony of Events</h2>
<p>The true power of <code>BaseEntityEvent</code> lies in its ability to orchestrate a symphony of events, each resonating with the changes within the domain. It is a testament to the elegance of event-driven architectures, where each event contributes to the narrative of the domain, enriching the application with a dynamic and responsive design.</p>

<h2>Epilogue</h2>
<p>The journey through the realm of <code>BaseEntityEvent</code> reveals a landscape where domain-driven design and event-driven architectures converge. Through creative examples and professional discourse, we have explored the essence of <code>BaseEntityEvent</code>, uncovering its role as a cornerstone in the architecture of modern, responsive applications.</p>


<h2>Conclusion</h2>

<p>The CleanCore Domain Base Entities offer a solid foundation for building applications following DDD principles. They provide common functionalities and promote consistent design practices, facilitating the development of expressive and maintainable domain models. The use of generic base classes and the merging of entities and DTOs further simplify domain entity management, making the code cleaner and less prone to errors.</p>
