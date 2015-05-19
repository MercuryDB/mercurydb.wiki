# HgDB Tutorial
* Doug Ilijev and Cole Stewart
* Dr. Don Batory
* The University of Texas at Austin
* For HgDB beta 0.6.3, last updated 2015-05-14
* https://github.com/mercurydb/mercurydb

---

# Introduction
This tutorial will explain all of the parts of the HgDB system and API. We will rely on an interactive example, which we will build up and explain in phases, with source code provided to guide you at each step. We will provide a link to the complete source code so far at the end of each phase, which you can build and play with on your own. We have tried to ensure that the code linked externally at each stage will compile and work as expected against the latest version of HgDB, even if the code in this document contains errors or becomes out of sync with the latest version of HgDB.

Through this tutorial, we will explain the API, its intended use, justification for included features (by exposition and example), and give as comprehensive a list of our features as possible so that this document can double as a technical reference.

_**Disclaimer: We use Java 8!**_
If you are squeamish about or unfamiliar with Java 7 and Java 8 features like lambdas, function references, the diamond operator, and other type inference features, you should be fine, but you may want to hang on tight (you may even learn quite a deal about those new Java features as you read this tutorial). Java 8 includes some essential features we needed to make the magic work, and also helps us provide a really nice syntax for some of the features of MercuryDB.

## Getting Started
**Required Tools:**
* Java 8 (HgDB depends on some new features in Java 1.8)
* Gradle <https://gradle.org/>
* Recommended Tools
* Java IDE (IntelliJ IDEA [preferred], or Eclipse Luna)

**Details:**
Before you get started, you need to have Gradle installed (as this is the build system we support, which is capable of running tasks in the order required to bootstrap and deploy an HgDB project). It is also recommended that you use an IDE which is friendly with Gradle such as IntelliJ IDEA, or to a lesser extent, Eclipse with the appropriate plugins.

We found that IntelliJ IDEA was a superior IDE for our development workflow, and that is the tool that we have used to do most of our development and testing.

See the [Building and IDE Support](https://github.com/MercuryDB/hgdb-example/wiki/Building-and-IDE-Support) page for more detailed instructions on how to setup these examples in your preferred IDE. 

# Phase 0: Setup

_source code:_

<https://github.com/mercurydb/hgdb-example/tree/master/phase-0>

In Phase 0, we will not yet use any of the features of MercuryDB. We will just create a basic “Hello, World”-style application which has all of the build components necessary to get a feel for how a MercuryDB project will be shaped. In the next phase, we will start using the real features of MercuryDB.

MercuryDB generates database logic using specifications given in Java classes as table schemas. First we must create a package for these table-schema classes. In our example, we will use:

    package examples.schema;

We would like to define a table schema to represent a Person. As a first pass, a person has a name, age, and gender. We will expand on this definition later, but this will be enough to get us started. We will define the class as follows (in the standard Java way, nothing fancy here yet), and we will provide a constructor and toString methods so we can make a simple application using this library code.

    // Person.java
    package examples.schema;

    public class Person {
	    private String name;
	    private int age;
	    private boolean gender; // male is true, female is false
 
	    public Person(String name, int age, boolean gender) {
        	this.name = name;
        	this.age = age;
        	this.gender = gender;
	    }
 
	    public String toString() {
        		return String.format("{name=%s, age=%d, gender=%s}",
                                       name, age, gender ? "male" : "female");
	    }
    }

_source code:_

<https://github.com/mercurydb/hgdb-example/blob/master/phase-0/src/schema/java/examples/schema/Person.java>

We will now create the equivalent of a “Hello, World” application for HgDB complete with Gradle scripts to get everything up and running. We simply want to create an instance of this library class and print out its representation.

We will create a new package for application code:

    package examples.app;

The distinction between library and package code will become clear later on as we build up this example. For now bear with us.

In our Main application, we simply want to create a single Person object and then print it out, and say hello to our friend, John Doe.

    package examples.app;
 
    import examples.schema.Person;
 
    public class Main {
	    public static void main(String[] args) {
    	    Person p = new Person("John Doe", 24, true);
    	    System.out.println(p);
	    }
    }

_source code:_

<https://github.com/mercurydb/hgdb-example/blob/master/phase-0/src/main/java/examples/app/Main.java>

Great! We’re almost there. Now we just need to set up a Gradle script.

The `gradle.build` script is provided with both the starter project and the phase 0 project. Here’s a link to the build script for phase 0:

<https://github.com/mercurydb/hgdb-example/blob/master/phase-0/build.gradle>

Now pop open a terminal, run `gradle run` (or just `gradle build` to check for errors if you don’t want to run the project -- `gradle run` will also run `gradle build`). All of the build tasks will be completely automated, some output will go by, and then you should hopefully get a print-out of our Person named John Doe, with all of his information displayed. Congratulations! “Hello, World” achieved!

Let’s also take a look at what else happened in the build process. Part of the build process uses MercuryDB to generate a class for every one of the classes in the database schema package. You should see a line in the build output like the following:

    Extracting class examples.schema.Person to
    src/main/java/examples/db/PersonTable.java in examples.db

That output lets you know which classes have been generated by the build process. Of course you can always go to the designated output directory to look at these classes. We would invite you to poke around in that file, except that there is basically nothing there at this phase except for some boilerplate and setup code, because we haven’t set up our schema class to have anything meaningful for the database yet.

## 0.1: More on Gradle

The details of the Gradle build system are out of the scope of this document and we recommend you read one of the many great tutorials on Gradle if you’d like to know more, but for the sake of the tutorial if you use our provided Gradle build scripts, you should be fine. In fact, you will need to change very little about this script when you setup your own project.

Near the top of the build script there is a set of fields which indicate the packages where each part of your source code can be found. You will need to update these fields to have the correct package names for your source code (e.g. `examples.schema`, below):

    project.ext.set('hgSchemaPackage', 'examples.schema')
    project.ext.set('hgDbPackage', 'examples.db')
    project.ext.set('hgAppPackage', 'examples.app')

That’s all there is to it! Happy building!

# Phase 1: Basic DB Features

_source code:_

<https://github.com/mercurydb/hgdb-example/tree/master/phase-1>

In Phase 1 we will introduce and motivate several basic features of MercuryDB and the associated APIs. In particular, the features we will explore in this phase are:

* The `@HgValue` and `@HgUpdate` annotations
* Using `@HgValue` on public methods to create a representation of internal fields as database table **values**
* Using methods marked `@HgUpdate` to update internal state and indexes
* The `HgDB` class and the `query` and `join` methods, which are the main interface to the database logic in MercuryDB applications
* The `HgStream` class and creating streams of the rows in a table
* Using the Java 8 Stream API to interact with `HgStream`s
* The `HgRelation` class and comparing fields of objects in the database
* The `TableID` class and creating table aliases for self-joins
* Joins, notably self-joins (we will cover joins between different tables as we add more table schema classes in future phases of this tutorial)

We designed MercuryDB to support well-accepted Java object-oriented programming standards (information hiding, encapsulation, polymorphism) while also allowing a huge amount of flexibility and providing all of the features you would expect from a classic database system. Also due to the complexity of the system, we wanted to design the API to be as transparent as possible (we don’t want users to NEED an IDE to figure out what exactly what is going on just so they can use the API). To this end, we designed an annotation system which users will use to markup their schema classes and provide MercuryDB with the information it needs to generate the database and table logic to do what you want it to do. This places more overhead on the programmer initially for ultimately a huge payoff in flexibility. Some of this will not become clear until later in this tutorial.

## 1.1: Values, Indexes, and Updates

If we are going to treat our schema classes as tables we need to indicate what values the class’s instance data represents. The way we choose the values defines the columns of the database table. In line with the Java practice of using getters and setters to access and modify data, we use the `@HgValue` and `@HgUpdate` annotations to mark which methods’ return values represent a **value** and which methods update those **values** respectively.

If you want a value to be indexed, you need to indicate this as a field of `@HgValue`, and in order to keep the database consistent, you must only update the state which is used to calculate that return **value** using methods which are marked as `@HgUpdate` for the same value. If **updater** methods corresponding to a **value** are not called in between calling that **value** method, then the **value** method must always return the same value.

There can only be one method marked `@HgValue(“somevalue”)` for a **value** called “somevalue”, but there can be any number of methods marked `@HgUpdate(“somevalue”)`. Additionally, you can specify that one method can update any or all of the **values** by providing an array of **value** names to `@HgUpdate`, as follows: `HgUpdate({“foo”, “bar”})`.

You need to import the following to use these annotations:

    import org.mercurydb.annotations.HgValue;
    import org.mercurydb.annotations.HgUpdate;
    import org.mercurydb.annotations.HgIndexStyle; // if used

Below we summarize all of the various ways these annotations can be written and their meanings.

### 1.1.1 @HgValue 
 
    /*
    Specify an unindexed value called "name" which
    represents the result of getName (a String).
    */
    @HgValue("name")
    public String getName() { /* ... */ }
 
    /*
    Specify a value called "ono" with an ORDERED index, which
    represents the result of getOrderNumber (an int).
    */
    @HgValue(value = "ono", index = HgIndexStyle.ORDERED)
    public int getOrderNumber() { /* ... */ }
 
    /*
    Specify a value called "pnos" with an UNORDERED index,
    which represents the result of getPartNumbers (a List<Part>).
    */
    @HgValue(value = "pnos", index = HgIndexStyle.UNORDERED)
    public List<Part> getPartNumbers() { /* ... */ }

In order to have an `ORDERED` index the return type needs to have a natural order, either by being a primitive type or by implementing the `Comparable<T>` interface.

In the example above, there might not be any useful concept of ordering for these Collection values, and we probably only care about equality, so we will use an `UNORDERED` index which will be faster for equality queries and joins, but which sacrifices any kind of speed for inequality-based operations (think HashMap for `UNORDERED` and TreeMap for `ORDERED`). Because of this trade-off we have specified the default behavior to be `UNINDEXED` and let the user decide whether they want to index a field and how to index that field based on their use case.

Because of limitations of the types we can supply to Annotations in Java, we can only use the “natural order” of objects for ORDERED indexing. The natural order is defined by implementing the Comparable<T> interface (and is automatic for primitive types). Therefore if you would like to define your own ordering for a type like `Collection<T>`, you should create a subclass of that type, and override the implementation of `int compareTo(T other)` to define the ordering. For example:

    class MyOrderedList extends ArrayList<Foo> {
        /**
          * Compare the Lists by the value of their
          * leading elements.
          */
        @Override
        int compareTo(Foo other) {
            return this.get(0).compareTo(other.get(0));
        }
    }

Note that it is possible to have Collections as values. We have implemented logic to deal with Collections as first-class database value types in the ways which make sense for Collections. 


### 1.1.2 @HgUpdate

    /*
     * Specify that setName() will update the value named "name".
     */
    @HgUpdate("name")
    public void setName(String str) { /* ... */ }

    /*
     * Specify that baz() will update the values named "foo" and "bar".
     * You can specify any number of values.
     */
    @HgUpdate({"foo", "bar"})
    public void baz() { /* ... */ }


These methods could update some internal state of the object which is not of the same type as the value it updates, but that's okay because all we care about is that the result of calling this method is that the corresponding `@HgValue`s have changed, and those `@HgValue`s will be automatically updated in any applicable indexes. Because the actual operation of this method is not our concern, we can allow any number of parameters of any type and a return value of any type for any method marked `@HgUpdate`.

It is important that the developer take note that they should not mark a method as an update for a particular value if it does not cause that named value to be updated because this will introduce inefficiencies into the program in the form of forcing additional unnecessary updates to any applicable indexes on those values.

### 1.1.3 Adding HgValues to the Person schema

Now that we understand how `@HgValue` and `@HgUpdate` can be used to define the structure of our tables, let’s add some annotations to our person class.

Person currently has three data fields, and it would make sense to include all of those as values in the Person table. Since the data is all private, we need to define methods to access that information. So we will follow the standard Java pattern of using `get*()` methods. Since the implementation of these is very straightforward we will omit them from this document. (Consult the linked source code for full details.) I will list the `getAge()` function here for reference:

    public int getAge() {
        return age;
    }

We want to add an `@HgValue` annotation to this so that HgDB knows that this method represents the value for the age of a Person. Essentially the idea here is to name a column of the Person table as “age” and have the data for that column be represented by the return value of this method. Note that the name of the value does not need to match the name of any elements inside of the class (method names or data fields), but that it **is** case-sensitive. We add such an annotation here.

    @HgValue("age") // or (value = "age")
    public int getAge() {
        return age;
    }

Now we could perform queries on our Person objects using just this information, but they would be inefficient, requiring a search through all objects of a table, as there is no index that can be used to optimize those queries. Since `int`s have a well-defined natural order, we will indicate that we would like this field to have an `ORDERED` index.

    @HgValue(value = "age", index = HgIndexStyle.ORDERED)
    public int getAge() {
        return age;
    }

Note that an `ORDERED` index is backed by something like a `TreeMap`, and so both insertion/update and lookup are O(log n) operations. If we knew that we would never need to know the ordering of the values in our queries, even though they have a natural order, we would prefer to use an `UNORDERED` index, because it would backed by something like a `HashMap`, which has O(1) insertion/update and lookup by equality. But if you ever tried to use inequalities for queries on these fields the runtime would be much longer and the results would be undefined.

We may want to treat the other fields as values and query them as well. Names, which are Strings, are naturally ordered lexicographically, so we would also like give the value “name” an `ORDERED` index. Since “gender” does not have a natural order, we will use an `UNORDERED` index.

Values do not have to be strictly backed by a private field. They can be computed in arbitrary ways from multiple fields or other values, or any other arbitrary code, and can even be of a completely different type. The point is any method can be marked as an `@HgValue` as long as the value it returns is consistent every time the method is called. The only situation in which a value should change is if a corresponding `@HgUpdate` method is called (see section 1.1.2 and 1.1.4). To demonstrate this in our example, we will use the “age” value to determine whether this person can legally smoke or drink in the United States.

    @HgValue(value = "canDrink", index = HgIndexStyle.UNORDERED)
    public boolean canDrink() {
        return getAge() >= 21;
    }

The method `canSmoke` is similar. Note that both methods use an `UNORDERED` index because booleans don’t have a useful ordering for our purposes.

Source code for this section:

<https://github.com/mercurydb/hgdb-example/blob/master/phase-1/src/schema/java/examples/schema/Person.java>

### 1.1.4 Adding HgUpdates to the Person schema

Now that we have named methods which represent the values in our schema, we need to indicate ways to update those values. Whenever a method can be used to change the return value of one or more `@HgValue`s, we need to mark it as an `@HgUpdate` with one or more names indicating the affected `@HgValue`s. In our schema, updating the name is very standard. We use a simple setter and mark it as an update for the value “name”. The value “gender” is similar.

    @HgUpdate("name")
    public void setName(String name) {
        this.name = name;
    }

However, in this schema, any update to “age” also updates the values based on “age,” so we must mark the setter for the `age` field as an update for the values “age,” “canSmoke,” and “canDrink.”

    @HgUpdate({"age", "canSmoke", "canDrink"})
    public void setAge(int age) {
        this.age = age;
    }

You can see the effects of updating values with these methods and then performing additional queries by reviewing and running the Main.java source code linked the following sections.

Source code for this section:

<https://github.com/mercurydb/hgdb-example/blob/master/phase-1/src/schema/java/examples/schema/Person.java>


## 1.2 Inserting and Viewing Contents of Tables

That concludes the definition of the schema for Phase 1. Now we will use the schema to create a main application where we will insert some data into the database and perform database-style queries and joins. The linked source code listing contains the data we insert, and it is recommended that you run the application (using `gradle run`) to see the results of the queries in the `main` method.

As part of the build process, we modify the bytecode of the schema classes to perform useful operations for the client code. With the annotations supplied, we are able to automatically insert any object constructed from one of the schema classes into the associated table for that schema class, and to update any applicable indexes when the `@HgUpdate` methods are called. This means that you can start using the database logic with essentially no extra coding overhead for your main application. You don’t even need to store the references to these objects anywhere, because they will be automatically stored in the database. If you want to remove an object from the Database and allow it to be destructed, you can do so by calling the `remove()` method from the appropriate table class, with a reference to the object you would like to remove from the database.

So, all we have to do is create some Person objects and we’re ready to start querying them. Once you’ve created some objects, the first task you might want to do to convince yourself that everything is working correctly is to actually view the table to verify that those objects are present.

In order to get a stream of all the values actually present in the `PersonTable`, you simply call `PersonTable.stream()`. The returned value is an `HgStream`, which is an Iterable, so we can call the Java 8 method `forEach` on it, and pass it a method reference to `System.out.println()` which will print out every line. That all sounds complicated, but it results in a very elegant one-liner which allows us to view the information in every `Person` in the `PersonTable`. This technique can be extended to perform arbitrary computations on all of the objects in a Table.

    PersonTable.stream().forEach(System.out::println);

Since we defined a `toString()` method for the `Person` class, the output will be easily readable and we’ll see the information we put into the `PersonTable` automatically by constructing objects. Everything checks out.

Source code for this section:

<https://github.com/MercuryDB/hgdb-example/blob/master/phase-1/src/main/java/examples/app/Main.java>

## 1.3 The HgDB Query Engine

MercuryDB defines the `HgDB` class which acts as the main interface to all of the database query and join logic the MercuryDB library implements. The result of any query or join is always a type of HgStream so the same types of logic and manipulations as described above apply if you want to view or manipulate the results. We’ll discuss the specifics of the types returned in the following sections. This section will cover only non-join queries.

Each generated Table class provides the following predicate generators for each of the following relations:

* eq (==)
* ne (!=)
* lt (<)
* le (<=)
* gt (>)
* ge (>=)

If using an `UNORDERED` index, then only `eq` and `ne` will work quickly, the others will be much slower (using nested loops and effectively doing an exhaustive search of the objects in the Table). If using an `ORDERED` index, then all of these will work quickly. The relations will perform the tests as you would expect and return a stream containing all of the objects from that table which match the query. The generators are classes that have a method corresponding to each named value in the schema class. You indicate the value you are querying by calling the method named after that value, and you indicate the value you’re querying against by providing it as an argument.

    // Query all people with ages >= 21
    HgStream<Person> stream =
        HgDB.query(PersonTable.ge.age(21));
    stream.forEach(System.out::println);

    // Query all people with first names beginning after I
    HgDB.query(PersonTable.ge.name("I"))
        .forEach(System.out::println);

You can provide any number of predicates to the `query()` method and the engine will return a stream where each object satisfies all of the predicates. All predicates must be on values in the same Table. You can supply multiple predicates on the same value. This allows for complex queries.

    HgDB.query(
            PersonTable.eq.gender(Person.Gender.MALE),
            PersonTable.lt.age(24))
            .forEach(System.out::println);

You can select a continuous range by providing complementary LT/LE and GT/GE predicates.

    HgDB.query(
            PersonTable.ge.age(18),
            PersonTable.le.age(21))
            .forEach(System.out::println);

You can select disjoint ranges or take disjunctions of predicates by doing separate queries and calling `concat` to concatenate the resulting streams.

    HgDB.query(PersonTable.lt.age(18))
            .concat(HgDB.query(PersonTable.gt.age(21)))
            .forEach(System.out::println);

The `predicate` method allows a user to specify any test by supplying a lambda which contains the necessary logic (or if you are more comfortable using an older Java syntax, by creating an anonymous subclass of HgPredicate and implementing the `test()` method). This will always be slow because the tests performed in the provided predicate cannot rely on the indexes which are internal to the classes. Still this can be potentially a very powerful option.

    // Query all people whose age is divisible by 2
    HgDB.query(PersonTable.predicate(p -> p.getAge() % 2 == 0))
            .forEach(System.out::println);

If you are unfamiliar with the lambda syntax, note that the left side of the arrow is a parameter of an inferred type, in this case a `Person` object, and the right side of the arrow is an expression which returns a boolean. Any objects for which this lambda returns true will be included in the stream. One can also use curly braces to define a function body and perform arbitrarily complex logic to perform the test.

Source code for this section:

<https://github.com/MercuryDB/hgdb-example/blob/master/phase-1/src/main/java/examples/app/Main.java>

# Phase 2: Joins

You can find source code for phase 3 here:

<https://github.com/MercuryDB/hgdb-example/tree/master/phase-3>

Phase 2 introduces the concept of relational joins. Joins are effectively queries which return tuples of records from multiple tables in a database. For those familiar with the more traditional SQL joins, it is important to note that all joins in MercuryDB are effectively “inner join” operations. This means that combinations of records are only added to the resulting join stream when both joined records satisfy the given predicate for the query. For SQL, this is traditionally the default join operation. In this phase of the tutorial, multi-table joins, self joins, and the tuple identification system will be presented. 


## 2.1 The Join API

Every join operation in MercuryDB must be processed via one of the static `join` methods available in the `HgDB` class. At the core, a single join query consists of two join keys defined by the generated table classes and a predicate. Any predicate is allowed via the `HgBiPredicate` interface, but only those static relations defined by `HgRelation` can take advantages of the indexing and hashing capabilities of the system.

## 2.3  Multi-Table and Self Joins

To explore a simple case where joins can be used with MercuryDB, we add 3 more classes to the schema, resulting in the following classes in `examples.schema`:

    FamilyEvent
    FamilyRelation
    FriendRelation

The 3 classes can be found at:

<https://github.com/MercuryDB/hgdb-example/tree/master/phase-3/src/schema/java/examples/schema>

The Person class is equivalent to the one used in the previous phase. The Family class represents a collection of relationships present in a single generational family:

    public class Family {
        private Person mother;
        private Person father;
        private List<Person> children;

        /* ... */
    }

The FamilyEvent class is simply a class to hold metadata regarding family events:
    
    public class FamilyEvent {
        private Family family;
        private LocalDate dateOfOccurrence;
        private String description;

        /* ... */
    }

### 2.3.1 Multi-Table Joins
The source for this section can be found at:

<https://github.com/MercuryDB/hgdb-example/blob/master/phase-3/src/main/java/examples/app/Main.java>

Every table in MercuryDB defines a join key for every value in the table similar to the way an extractor for single-table queries is defined for every value in the table. Observe the following join query in the Main class of phase 3:

    HgDB.join(
       PersonTable.on.birthday(),
       FamilyEventTable.on.date()
    ).forEach(System.out::println);

Each table has a static variable named `on` which yields access to the join keys for that table. The key gives the join method access to the default stream for the table, an index for that value if an index is present, and a method of extracting the correct value given an instance of the containing class. The above join is logically equivalent following SQL query:

    SELECT * FROM PERSON JOIN FAMILYEVENT WHERE   
    PERSON.BIRTHDAY=FAMILYEVENT.DATE

The predicate used by default is equality and is omitted in the above join query. In the predicate below a custom relation is used. This predicate is of the type HgBiPredicate, which is an interface that defines one boolean method, `test()`, which returns true if the records on each side of the join are to be included in the result and false otherwise. An example which uses this interface can be seen in the below query which returns a stream of tuples which contain every person that was a teenager during a corresponding family event:

    HgDB.join(
       PersonTable.on.birthday(),
       FamilyEventTable.on.date(),
       (LocalDate d1, LocalDate d2) -> {
           long diff = ChronoUnit.YEARS.between(d1, d2);
           return diff < 20 && diff > 10;
       }
    ).forEach(tuple -> {
        Person p = tuple.get(PersonTable.ID);
        FamilyEvent fe = tuple.get(FamilyEventTable.ID);
        /* ... */);

There’s quite a lot going on here. The join operation makes use of a custom relation, so the join algorithm is reduced to nested loops. The most important point here is what follows the join call. The return type of all join methods in MercuryDB is `HgTupleStream`, which is essentially an `HgStream<HgTuple>`, or simply a stream of tuples. Java 8 allows us access to the forEach method because of the HgStream’s Iterable nature, which we use above, but note we could have used a for each loop all the same. HgTuples are coupled tightly with the stream that contains them. In fact, HgTuple is an inner class of HgTupleStream. When a stream is created, the stream is immediately told the id’s for the objects it is going to contain, and it creates specific unique indexes sequentially starting at 0 for each id. In this case those id’s are the default id’s for Person and FamilyEvent, which are defined by PersonTable.ID and FamilyEvent.ID. When a tuple is created, it asks its containing stream what indexes it has saved for those types and fills in its Object array accordingly. We can extract values from the tuple using the `get(TableID<T>)` function.

### 2.3.2 Self Joins

When joins are performed between different tables, using the default table ID’s is perfectly fine, and encouraged as it makes the query more concise. However, when performing self joins, it is not possible to use the default identifier for the records in the join result because we need to reference the records in the tuple as separate entities even though they are the same type. This is done through a tuple identification system in the TableID class. ID’s can be made in one of two ways:

1. By creating a permanent id -- TableID.createName()
2. By creating a temporary alias -- TableID.createAlias()

Once a temporary alias is made, permanent identifiers can no longer be made. The generated tables make use of the permanent id generation. The same technique can be seen at the top of Main:

    public static final TableID<Person> PERSON_ALIAS =     
        TableID.createName();
    public static final TableID<Family> FAMILY_ALIAS_0 = 
        TableID.createName();

A temporary alias is created inside the main method as well, but note that we could have  made it permanent with the others just as well. The temporary alias in main is shown below:

    TableID<Family> FAMILY_ALIAS_1 = TableID.createAlias();

The below join query is a self join on the family table which returns all family pairs in which the children of the family referenced by FamilyTable.ID are grandchildren of the father in the family referenced by FAMILY_ALIAS_0, and we can simply follow the references in the given families to retrieve the corresponding grandfather and grandchildren:

    System.out.println("\np2 == grandfather of p1 on father’s side");
    HgDB.join(
       FamilyTable.as(FamilyTable.ID).on.father(),
       FamilyTable.as(FAMILY_ALIAS_0).on.children(),
       HgRelation.IN
    ).forEach(t -> {
        Family f1 = t.get(FamilyTable.ID);
        Family f2 = t.get(FAMILY_ALIAS_0);
        /* ... */
    });

Because children are stored as a Collection in the Family class, we had to use the `IN` relation, which in this case tested if the children Collection contained the father for every pair of families in the table.

### 2.3.3 Joining 3 or More Tables

The Join API allows for the use of more than one join predicate in a join operation. When more than one predicate is used in a join operation, each predicate must be wrapped in a JoinPredicate object. The following example returns all people who have friends with a father that is friends with the parent of the source person. Note that in the below example how we use multiple aliases for a single table and how we utlize the built-in predicates in HgRelation as well as custom predicates defined by typed lambda expressions. Also, when we need to define a predicate which needs to use the record from the table itself, we use the onReference() join key function. For instance, in the second predicate of the query below, we want to compare the mother and father of each family relation from the table with the person value of the friend relation. Specifying a specific value of the family relation as a join key would not allow access to both the mother and father of the family at the same time. The onReference() function allows us a simple identity extractor that affords us access to more powerful custom predicates like below.

    TableID<FriendRelation> friendId1 = TableID.createAlias();
    TableID<FamilyRelation> familyId1 = TableID.createAlias();
    TableID<FriendRelation> friendId2 = TableID.createAlias();
    TableID<FriendRelation> friendId3 = TableID.createAlias();

    HgDB.join(
       new JoinPredicate(
               FriendRelationTable.as(friendId1).on.person(),
               FamilyRelationTable.as(familyId1).on.children(), 
               HgRelation.IN),
       new JoinPredicate(
               FamilyRelationTable.as(familyId1).onReference(),
               FriendRelationTable.as(friendId2).on.person(),
           (FamilyRelation family, FriendRelation friend) ->
             family.getMother().equals(friend.getPerson())
             family.getFather().equals(friend.getPerson())),
       new JoinPredicate(
               FamilyRelationTable.as(familyId1).onReference(),
               FriendRelationTable.as(friendId3).on.friends(), 
           (FamilyRelation family, FriendRelation friend) ->
             friend.getChildren().contains(family.getMother())
          || friend.getChildren().contains(family.getFather()))

When multiple join predicates are used, a simple set of heuristics is used to calculate the order in which to process the join. If the predicates do not unify, meaning there is no logical way to perform the given set of joins in any order, an exception is thrown. The index with the smallest result will be used first, and then hash joins are performed where applicable, and then finally the joins which are known to be reduced to nested loops are performed. The join operations could also be chained together manually, but we encourage the use of this API, as its performance will continue to be improved upon. In these examples, the `IN` relation reduces the joins to nested loops always, but we are currently working on a new set of join algorithms for collection-based joins. 

## 2.4 The Graph API

The Graph API for MercuryDB is implemented such that a join operation defines the edges between the nodes in the graph. We can then use the graph for direct queries or as a join predicate that tests for reachability between the nodes. The class for creating such graphs is found in HgQueryGraph. The examples for this section can be found at:

<https://github.com/MercuryDB/hgdb-example/blob/master/phase-3/src/main/java/examples/app/Main.java#L183>

### 2.4.1 Creating an HgQueryGraph

Creating an HgQueryGraph requires 3 things:
1. An HgTupleStream, which is the result of a join operation
2. The tuple source extractor for source nodes in the graph
3. The tuple target extractor for target nodes in the graph

The first argument is an `HgTupleStream` instance which is the result of a join operation. The join operation defines an inherent relation which was specified in the predicate of the join. The second argument is the extractor for extracting the objects used for source nodes from the tuples within the stream from the first argument. The last argument does the same, but for the keys to the target nodes. These are the same types of extractors used for queries and joins in MercuryDB, and the extracted types must be the same for the graph to have any meaning The meaning of these arguments will be more apparent with a concrete example.

Consider the example where we want to know every grandparent of every person. We do this by performing a join operation, checking if the father or mother of one family is a member of the children in another. This is similar to the join we saw in 3.3.2. We then say that for each tuple in the result from the join, we are going to use the family references themselves as keys to nodes in the graph, and we are going to form edges from the family in the tuple referenced by `FAMILY_ALIAS_1` to the family referenced by `FAMILY_ALIAS_0`. In the predicate of the join we formed a relation that checks if a parent is in the children list of another family. In the edge schema present in the last two arguments we say we want to store edges in the opposite direction. 

    HgQueryGraph<FamilyRelation> graph = new HgQueryGraph(
       HgDB.join(
               FamilyRelationTable.as(FAMILY_ALIAS_0).onReference(),
               FamilyRelationTable.as(FAMILY_ALIAS_1).on.children(),
               (FamilyRelation f1, List<Person> children) ->
                       children.contains(f1.getMother()) || children.contains(f1.getFather())),
       FamilyRelationTable.reference(FAMILY_ALIAS_1),  // source key for nodes in graph
       FamilyRelationTable.reference(FAMILY_ALIAS_0)); // target key for nodes in graph

As the join stream is iterated over, the extractors pull the keys out from each tuple. The graph keeps track of a map of keys to internal Nodes. If the key, in this case a family instance, has not been seen, an entry is placed into this map. If it has been seen, the key is retrieved. In both cases the node associated with the target key is added the association list of the source key. 

### 2.4.2 Using a Reachability Predicate in a Join (Transitive Closure)

After we have built the graph, we now have access to a new, more powerful set of queries based on the relations defined by the join. In the example’s case, we can now see if a person is a descendant of another person, and we can in fact see all people that are descendants of another person. Simply checking to see if a person is a descendant of another person is a check for reachability from one node to another node in the graph. The graph has a method which returns an HgBiPredicate that can be used in the relation for a join. The following query returns all pairs of FamilyRelation instances in which the father or mother of the family referenced by `FAMILY_ALIAS_1` is present in the children list of the family referenced by `FAMILY_ALIAS_0`.

    HgDB.join(
       FamilyRelationTable.as(FAMILY_ALIAS_0).onReference(),
       FamilyRelationTable.as(FAMILY_ALIAS_1).onReference(),
       graph.reachabilityPredicate()).forEach(t -> {
           FamilyRelation f1 = t.get(FAMILY_ALIAS_0);
           FamilyRelation f2 = t.get(FAMILY_ALIAS_1);
           /* f2.children is descendant of f1.father, f1.mother */ }));

### 2.4.3 Querying the Graph Directly

We can also query the graph directly without using a join. In the following example, we query for all descendants of every family in the table using a graph traversal from every family in the `FamilyRelationTable`:

    FamilyRelationTable.stream().forEach(f -> {
        System.out.print(f.getFather().getName() + ", " +   
                    f.getMother().getName() + " is ascendant of ");

        // query graph starting from family
        graph.breadthFirstFrom(f).forEach(fSub -> {
            fSub.getChildren().forEach(child -> System.out.print(child));
        });
    });

# Phase 3: Inheritance and Polymorphism

This phase is currently a work in progress. The important thing to note is that the inheritance found in the schema will be represented in the tables. Indexes are always updated in their proper table, meaning, an “Employee” table update will also update the “Person” table given that Employee is a subclass of Person. 

