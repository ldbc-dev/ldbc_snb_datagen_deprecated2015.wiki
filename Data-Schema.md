The data schema of a benchmark defines the structure of the data generated in terms of entities,
their relationships and their attributes. In the case of the LDBC SNDG, the dataset generated represents a snapshot of the activity of a social network for a period of time. The following figure describes the schema of the data generated using UML.

![Data Schema UML](https://raw.github.com/wiki/ldbc/ldbc_socialnet_bm/images/sndg_uml.png)

## **_Person_**

Persons represent avatars of real world people
and these are created when a person joins the social network. These avatars contain information regarding the real world person the avatar represents, as well as network information related to the avatar creation process. 
### Attributes 
* _firstName_ : The first name of the person.
* _lastName_ : The last name of the person.
* _gender_ : The gender of the person.
* _birthday_ : The birthday of the person.
* _email_ : The set of emails the person has.
* _speaks_ : The set of languages the person speaks.
* _browserUsed_ : The browser used by the person when he/she registered to the social network.
* _locationIP_ : The IP of the location from which the person was registered to the social network.
* _creationDate_ : The date of creation of the person in the social network.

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

Persons are connected to universities and companies by means of relations **_studyAt_** and **_workAt_**, which represent the organizations where the persons have studied and worked at respectively. Thes relations can have a cardinality of zero or more. 

### Attributes of _studyAt_
* sta
### Attributes of _workAt_

The **_studyAt_** relation records the graduation year, while _workAt_ records the year the person started working for the company. _University_ and _Company_ are sub-entities of _Organization_ and each _isLocatedIn_ a _City_ and a _Country_ respectively. 

## **_Tag_, _Forum_, _Post_, _Comment_ and _Moderator_**

A _Person_ is interested (_hasInterest_) in zero or more _Tag_s. Each _Tag_ can belong to different _TagClass_es, that form a hierarchy of classes. A _Person_ can be the _Moderator_ of a _Forum_. A _Forum_ can have at most one _Moderator_ by means of the  _hasModerator_ relation, and has at least one _Person_ as a member (_hasMember_). It also has a _title_ and a _creationDate_. The SNDG schema records the _joinDate_, which is the date that a _Person_ joined the forum. A _Forum_ can be tagged with zero or more _Tags_ that record the topics of interest of the forum. A _Forum_ has at least one published _Post_ by means of the _containerOf_ relation. A _Post_ has a _content_, is written in some language and/or is associated with an _imageFile_. Similar to _Forums_, _Posts_ are tagged with zero or more _Tags_. _Persons_ like zero or more _Posts_ - the date the person indicated that she likes the _Post_ is recorded using the _creationDate_ attribute of _Like_. _Persons_ can comment posts where a _Comment_ is just a simple text (attribute _content_). _Posts_ and _Comments_ are messages and carry information such as the _creationDate_, the _browserUsed_ and the _locationIP_.