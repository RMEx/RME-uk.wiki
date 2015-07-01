One of the most limited thing in RPGMaker is database. In fact, we are not able to create new fields or tables. We are only able to add recordings in already defined structures. RME's philosophy is to extend RPGMaker, hence our will to make an extensible database system capable of fulfilling any needs.

## A bit of terminology
To be both you and us on the same wavelength, here is some vocabulary that we will use in this section.

*   A **table** is a structure which holds a bunch of data, it consists of fields and records
*   A **field** (also known as column) is a set of data values contained in a table, and which all share the same type
*   A **record** (also known as row) is an entry in the table
*   A **primary key** is a field used to identify a record from another and thus permits to indexate records
*   A type is a table's domain restrictions (but that is optionnal to know ;))

Here's is an example showing what these words refer to in RPGMaker's database:

![RPGMaker Database](http://biloucorp.com/BCW/Nuki/RME/db.png)

As you can see, we are able to add records to the database, but we can't alter its structure.

## Two database types added
Two databases have been added with RME. The first one is an extension of the initial RPGMaker database. It allows you to describe static data (these data won't mutate during the game, like constants). The second one is a dynamic database. This last one is empty at game's launch and will be filled during the game (and saved when player saves his progression). Typically, the static database allows you to describe new data structures while the dynamic one use these data structures to store the data corresponding to a peculiar game session.
The creation's process of these two databases is quite identical.

### Typed fields
Database's fields are typed. It means that when the game starts, the database checks their validity (if possible). So it is mandatory to express the type of these fields.

### Table's creation
Usually, table's creation is done through the script's editor. We've taken the habit to reserve a range of "free scripts" under the RME's scripts, where we freely write the declaration of our tables.
Here is how we describe a table:

```ruby
class TableName < TableType
  pk type :primary_key_field
  type :another_field
  type :yet_another_field
end
```
In `type :some_field`'s line, you have to replace `type` with the desired type (such as boolean, integer or string). For instance, this is how we can describe a Quest in the static database.

```ruby
class Quest < Static::Table
    pk integer :id
    string :name
    string :description
    integer :gold
    integer :exp
end
```

And as far as we want to know if the Quest is whether finished or not during the game, we will represent quests like that in the dynamic database:

```ruby
class Game_Quest < Dynamic::Table
    pk integer :quest_id
    boolean :finished
end
```
Where the primary key is the Quest's id, as described in the static Quest table.
Every field has to be typed in order to be converted when a value is inserted.

#### About the primary key
The primary key represents the index of a record. It is unique and that is the data which allows us to clearly and objectively identify one record from another. Hence it is absolutely compulsory to define it !

#### List of already defined types
Types are a little fancy thing (implemented for ethical reasons !) which allows to improve a database's reliability. Before heading to a table's creation, it is highly recommended to think about the types that you will use :

*    `integer` type which represents integers
     * _Other names_ : `int` `natural` `fixnum`

*    `float` type which represents floating values (approximation of real numbers)
     * _Other names_ : `double` `real` `numeric`

*    `string` type which represents text (sequence of characters)
     * _Other names_ : `text` `raw`

*    `boolean` type which represents boolean values (true ou false), just like RPGMaker switches
     * _Other names_ : `bool` `switch`

*    `poly` type which represents any RGSS/Ruby data (an ugly type which can mutates in any types... yuck)
     * _Other names_ : `polymorphic` `script` `rgss`

##### Types declared in the RGSS
RGSS types are a little bit curious because they only store the ID of a former database's element but when you call them, the refering Ruby object is given. (That's an handy tool to make clean relations between the RPGMaker database and your custom ones)

*    `actor` type which represents an actor (a hero)
*    `klass` type which represents characters' classes
*    `item` type which represents items
*    `weapon` type which represents weapons
*    `armor` type which represents armours
*    `enemy` type which represents enemies (monsters)
*    `troop` type which represents groups of enemies
*    `state` type which represents states in which a character can be put
*    `animation` type which represents animations
*    `tileset` type which represents tilesets
*    `mapinfo` type which represents maps' informations
*    `map` type which represents maps

As stated in this section's introduction, these types provides easy access of RPGMaker static data. They can not be used as primary key.

##### The peculiar type: List
It sometimes happens that a field needs to be a collection of data, for such cases there is a type's constructor which take a list as an argument:
*    `list :type, :name` : It is also possible to imbricate lists into lists (making lists of lists of integers' lists, for instance), but for those who don't want to be annoyed with types' deduction, you can use the __ugly polymorph type__)

##### One last example
```ruby
# A really strange table
class Strange_Table < Static::Table
	pk integer :id
	string :name
	string :nickname
	boolean :male
	list :integer, :parents_ids
	actor :heroes
end
```

##### Knowing the schema of a table
In game, it is possible to know the schema of a table without having to read it in the scripts' editor. Actually, it is as simple as doing: `Table.schema`, where `Table` is the name of the table whom you want to know the description.
For instance, `Strange_Table.schema` is the command to do to get informations about our previous example.

## Insertions in the dynamic database
Insertions in the dynamic database could be done through the scripts' editor, or through an event call. Syntax is: `TableWhereIWantToInsertSomething.insert(Field1Value, Field2Value, Field3Value etc.)`. All fields need to be given (no one can be passed oved).

## How does the static database work ?
Project execution through the editor will generate database's filling's files in the `Database/tables/` directory (located at the root of your project). A static table is a `csv` file (editable via Excel or LibreOffice Calc) that you can fill manually. Each line represents a new record. The execution in test mode creates also a `Data/StaticDB.rvdata2` file which contains a compiled version of the static database. Hence, when you have finally done your game, the `Database` directory will be deleted during the compilation (and encryption).
(The `backups` directory will be presented in the next section, the `views` directory contains data related to the tables' configuration and have to be left the way they are: no modification or exploitation)

### Altering the structure of a table
If a table as already been built and you want to alter it in some way (for instances: changing its structure, changing the name or type of a field or adding new fields) the table will be emptied. In fact, the script can't determine how to adapt what was stored in the former structure to fit the new one. Anyway, don't panic ! Before the modification, the previous version of the table is stored in the `Database/backups` directory, with an unique identifier. What is stored inside a table won't be lost despite a modification in its structure.

### Deleting a table
If a table is deleted, the related `csv` file will be moved into `Database/backups`. A priori, no table is lost without the user express will. You are able to empty (or delete) this directory at any moment. If the table is not deleted from the scripts' editor, the related `csv` file will be recreated (but it will be blank this time).

### Example of tables' and fields' creation in pictures

![What a gif](http://biloucorp.com/BCW/Nuki/RME/exDB.gif)


### Accessing fields
>In this section, knowledge in `array`/`hash` is hardly advised ;).

Inserting data is a cool thing, but it is really useless if we cant retrieve informations from a table.

##### Counting table's records
Counting the records of a table is as simple as using the method `count` on this table. For instance, we use `Quest.count` to retrieve the number of saved quests.

##### Retrieving a peculiar record
As it has been previously told, the information which is used to identify a record from another is its primary key. Therefore, you must know the primary key of the record that you want in order to retrieve it. The command to retrieve a record looks like that: `Table[ItsPrimaryKey]`. For instance, `Quest[1]` will return the following Quest object `(1, "Kill slimes", "You have to kill 10 slimes", 100, 200)`. To access a record's field, you only have to suffix it with the name of the field. If we want the name of the Quest n°1, we will do `Quest[1].name`.

##### Iterating over a table
It is possible to iterate over a table, thanks to the `Table.each{|pk, record| do_what_you_want_here}` command. The two variables contained inside the two vertical bars stand for: the primary key (`pk`) of the current record and the current record (`record`).
For instance, we will do something like that to display the primary key and name of every defined quests:
```ruby
Quest.each do |pk, record|
	p "#{pk} -> #{record.name}"
end
```
Iterating over a table works exactly the same way as iterating over an Hash in Ruby, where the index stands for the record's primary key.

##### Retrieving all table's records
To retrieve all the records contained inside a table, use `Table.all` command. It will return an Hash where each line has the primary key for index, and the record for value ( `{primary_key => record}` ). For instance, `Quest.all` returns all the Quest objects.

### Peculiar cases in dynamic mode
As it was stated in previous sections, the __dynamic__ database allows, as opposed to __static__ database, to take in consideration updates during the game. Thus, it is possible to update records. Adding, deleting or editing records are actions that you can do during the game. The insertion process is exactly the same as the one for static database, and it can be done at every moment during the game.
*    `Table.delete(primary_key)` will delete the record identified by the given `primary_key` from the table `Table`.
*    `Table.delete_if{|pk, record| predicate}` will delete records which comply with the given predicate from the table.

For instance, to delete all the quests (`Game_Quest` this time) whose rewarded gold is above 10:
`Game_Quest.delete_if{|pk, record|, Quest[record.quest_id].gold > 10}` (Factually, this composed request will interrogate the static table `Quest`).

Modifying a field is as simple as assigning a value to the field. Here's a demonstration:

`Game_Quest[10].finished = true`, the dynamic quest whose ID is 10 will have its field `finished` set to `true`. Nothing really complicated, isn't it ?

### Standard database's mapping
To take advantages of this marvelous and really pleasant syntax

To make this marvelous and really pleasant syntax even more enjoyable, we extended it to work with all others RPGMaker's data. The script builds (static) tables corresponding to the standard RPGMaker's database. They are prefixed with `VXACE_` and their name are in uppercase:

*    `VXACE_ACTOR`
*    `VXACE_CLASS`
*    `VXACE_SKILL`
*    `VXACE_ITEM`
*    `VXACE_WEAPON`
*    `VXACE_ARMOR`
*    `VXACE_ENEMY`
*    `VXACE_TROOP`
*    `VXACE_STATE`
*    `VXACE_ANIMATION`
*    `VXACE_TILESET`
*    `VXACE_MAP`

All these tables are available and all the functions usable on static tables can be as well used on them. If you want to know which fields is contained in each of these tables, head back to `RPG`'s module documentation of RPGMaker VX Ace. Their types have been wisely inferred, so data are typed (even lists).

#### VXACE_MAP table's specification
This table is a bit special because it merges data from `MapInfo` and `Map`. Therefore, you can access fields of both tables via one single record. For instance, you can get map's notes through the command: `VXACE_MAP[ID].note` where `ID` stands for the map's ID.

### Internal tables
RME use internal tables to work. Conventionally, they are all prefixed with the capital letter `i`. For instance, `IColor` stores defined colours. If by any chance you came to delete one of these tables, don't worry: these files are regenerated if they don't exist.

## Conclusion
This tool is a bit difficult to understand and use for a beginner, it is recommanded to have some bases in programming (especially with Ruby). Nevertheless, it can really come in handy to create more elaborated systems. We use it internally for various things, such as the tool to display text on screen !