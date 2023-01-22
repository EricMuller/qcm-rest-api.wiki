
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

##### Unidirectional one-to-many association

If you use the @OneToMany annotation with @JoinColumn, then you have a unidirectional association.

>@OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
>@JoinColumn(name = "post_id")
>private List<PostComment> comments = new ArrayList<>();

##### Bidirectional one-to-many association

If you use the @OneToMany with the mappedBy attribute set, you have a bidirectional association.

>@OneToMany(
>    mappedBy = "post",
>    cascade = CascadeType.ALL,
>    orphanRemoval = true
>)
>private List<PostComment> comments = new ArrayList<>();

>@ManyToOne(fetch = FetchType.LAZY)
>private Post post;


For a bidirectional association, you also need to have two utility methods, like addChild and removeChild.

>public void addComment(PostComment comment) {
>    comments.add(comment);
>    comment.setPost(this);
>}

>public void removeComment(PostComment comment) {
>    comments.remove(comment);
>    comment.setPost(null);
>}






