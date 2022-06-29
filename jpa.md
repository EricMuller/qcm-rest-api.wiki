
## OneToMany FetchType

From the [JPA 2.0 spec](http://download.oracle.com/otndocs/jcp/persistence-2.0-fr-oth-JSpec/), the defaults are:

OneToMany: LAZY

ManyToOne: EAGER


ManyToMany: LAZY

OneToOne: EAGER

And in hibernate, all is Lazy

**UPDATE**:

The latest version of Hibernate aligns with the above JPA defaults.

## @JoinColumn Annotation
In a One-to-Many/Many-to-One relationship, the owning side is usually defined on the ‘many' side of the relationship. It's usually the side which owns the foreign key.