The data schema of a benchmark defines the structure of the data generated in terms of entities,
their relationships and their attributes. In the case of the LDBC SNDG, the dataset generated represents a snapshot of the activity of a social network for a period of time. The following figure describes the schema of the data generated using UML.

![Data Schema UML](https://raw.github.com/wiki/ldbc/ldbc_socialnet_bm/images/sndg_uml.png)
# Entities

## **City**
City is a sub-class of a Place, and represents a city of the real world.

## **Comment**
Comment is a sub-class of a Message, and represents a comment of a person to an existing post.

### Attributes
* content: Contains the textual content of the comment.

## **Company**
Company is a sub-class of an Organization, and represents a company where persons work.

## **Continent**
Continent is a sub-class of a Place, and represents a continent of the real world.

## **Country**
Continent is a sub-class of a Place, and represents a continent of the real world.

## **Forum**
Forum represents a forum where persons and join and post messages about a topic.

### Atributes
*  title: The title of the forum.
*  creationDate: The date when the forum was created.

## **Message**
Message is an interface that represents a message created by a person.

### Attributes
*  browserUsed: The browser used by the Person to create the message.
*  creationData: The date the message was created.
*  locationIP: The IP of the location from which the message was created.

## **Organization**
Organization represents an institution of the real world.

### Attributes
*  name: The name of the organization.

## **Person**
Person represents avatars of real world people
and these are created when a person joins the social network. These avatars contain information regarding the real world person the avatar represents, as well as network information related to the avatar creation process. 
### Attributes 
* firstName: The first name of the person.
* lastName : The last name of the person.
* gender : The gender of the person.
* birthday : The birthday of the person.
* email : The set of emails the person has.
* speaks : The set of languages the person speaks.
* browserUsed : The browser used by the person when he/she registered to the social network.
* locationIP : The IP of the location from which the person was registered to the social network.
* creationDate : The date of creation of the person in the social network.

## **Place**
Place represents a place in the world.

### Attributes
*  name: The name of the place.

## **Post**
Post is a sub-class of Message to be posted in a forum. Posts are created by persons into the forums where they belong.

### Attributes
*  content: The textual content of the post.
*  language: The language of the post.
*  imageFile: An image file attached to the post.
 
## **Tag**
Tag represents a topic or a concept.

### Attributes
*  name: The name identifying the tag.

## **TagClass**
TagClass represents a class or a category used to build a hierarchy of tags.

### Attributes
*  name: The name of the class.

## **University**
University is a sub-class of Organization, and represents an institution where people can study.

# Relationships

## **containerOf[Forum->Post]**
A directed relationship used to model those Posts contained by a forum.

## **follows[Person->Person]**
A directed relationship used to model those persons followed by a person.

## **hasCreator[Message->Person]**
A directed relationship used to model the person that created a message.

## **hasInterest[Person->Tag]**
A directed relationship used to model the interesting tags for a person.

## **hasMember[Forum->Person]**
A directed relationship used to model the members of a forum.
### Attributes
*  joinDate: The date when the person joined the forum.

## **hasModerator[Forum->Person]**
A directed relationship used to model the person that is the moderator of a forum.

## **hasTag[Post->Post]**
A directed relationship used to model the tags identifying the topics of a post.

## **hasTag[Forum->Tag]**
A directed relationship used to model the tags identifying the topics of a forum.

## **hasType[Tag->TagClass]**
A directed relationship used to model the classes of a tag.

## **isLocatedIn[Company->Country]**
A directed relationship used to model the the countries where a company operates.

## **isLocatedIn[Message->Country]**
A directed relationship used to model the country from where a message has been post.

## **isLocatedIn[Person->City]**
A directed relationship used to model the city where a person lives.

## **isLocatedIn[University->City]**
A directed relationship used to model the cities where a university is present.

## **isPartOf[City->Country]**
A directed relationship used to model the country where a city belongs to.

## **isPartOf[Country->Continent]**
A directed relationship used to model the continent where a country belongs to.

## **isSubclassOf[TagClass->TagClass]**
A directed relationship used to model the hierarchy of classes.

## **knows[Person<->Person]**
An undirected relationship used to model the friendship relationships between persons.
## **likes**
## **replyOf**
## **studyAt**
## **workAt**


----------------------------------------------
# OLD
## **_Person_**

The first time a person connects to the Social Network, it registers the IP address and the browser used. A person has one or more email addresses, speak one or more languages that are official or commonly spoken in her country, or even foreign languages. Persons in the social graph are connected to others by establishing friendships. The facts that a person may know and follow zero or more persons, are recorded by the **_knows_** (symmetric relationship) and **_follows_** relationships. Each person is **_locatedIn_** a city, which represents the city where he/she lives. 

##**_City_, _Country_ and _Continent_**

Entities _City_, _Country_ and _Continent_ are defined as sub-concepts of _Place_.
### Atributes
* _name_ : The name of the place.

The SNDG schema records the regional correlation between the entities using the transitive **_partOf_** relationship. That is, a city is part of a country, whereas a country is part of a continent.

## **_University_ and _Company_**

Entites _University_ and _Company_ are sub-concepts of _Organization_. 
### Attributes
* _name_ : The name of the organization. 

Persons are connected to universities and companies by means of relations **_studyAt_** and **_workAt_**, which represent the organizations where the persons have studied and worked at respectively. These relations can have a cardinality of zero or more. _University_ and _Company_ are located in a city and a country respectively, which is represented by means of the _isLocatedIn_ relations. 

### Attributes of _studyAt_
* _classYear_ : The graduation year of the person.

### Attributes of _workAt_
* _workFrom_: The year the person started to work at the company.

## **_Tag_, _Forum_, _Post_, _Comment_ and _Moderator_**

A _Person_ is interested (_hasInterest_) in zero or more _Tag_s. Each _Tag_ can belong to different _TagClass_es, that form a hierarchy of classes. A _Person_ can be the _Moderator_ of a _Forum_. A _Forum_ can have at most one _Moderator_ by means of the  _hasModerator_ relation, and has at least one _Person_ as a member (_hasMember_). It also has a _title_ and a _creationDate_. The SNDG schema records the _joinDate_, which is the date that a _Person_ joined the forum. A _Forum_ can be tagged with zero or more _Tags_ that record the topics of interest of the forum. A _Forum_ has at least one published _Post_ by means of the _containerOf_ relation. A _Post_ has a _content_, is written in some language and/or is associated with an _imageFile_. Similar to _Forums_, _Posts_ are tagged with zero or more _Tags_. _Persons_ like zero or more _Posts_ - the date the person indicated that she likes the _Post_ is recorded using the _creationDate_ attribute of _Like_. _Persons_ can comment posts where a _Comment_ is just a simple text (attribute _content_). _Posts_ and _Comments_ are messages and carry information such as the _creationDate_, the _browserUsed_ and the _locationIP_.