The data schema of a benchmark defines the structure of the data generated in terms of entities,
their relationships and their attributes. In the case of the LDBC SNDG, the dataset generated represents a snapshot of the activity of a social network for a period of time. The following figure describes the schema of the data generated using UML.

![Data Schema UML](https://raw.github.com/wiki/ldbc/ldbc_socialnet_bm/images/sndg_uml.png)

**_Person_**

Persons represent avatars of real world people
and these are created when a person joins the network. These avatars record information regarding the real world person the avatar represents, as well as network information. Attributes _firstName_, _lastName_, _gender_, _birthday_, _email_ and _speaks_ fall into the first category whereas _browserUsed_, _locationIP_, _creationDate_ fall into the second. The first time a person connects to the Social Network registers the IP address and the browser used. A person has one or more email addresses, speak one or more languages that are official or commonly spoken in her country, or even foreign languages. Persons in the social graph are connected to others by establishing friendships. The facts that a person may know and follow zero or more persons, are recorded by the relationships knows (symmetric relationship) and follows. Each person is _locatedIn_ a city. 

**_City_, _Country_ and _Continent_**

Cities, countries and continenes represent places in hierarchy fashion: concepts _City_, _Country_ and _Continent_ are defined as sub-concepts of Place. The SNDG schema records the regional correlation between the entities using the transitive _partOf_ relationship.

**_University_ and _Company_**

A person has studied (relation _studyAt_) and worked (relation workAt) at zero or more universities and companies respectively. The _studyAt_ relation records the graduation year, while _workAt_ records the year the person started working for the company. _University_ and _Company_ are sub-entities of _Organization_ and each _isLocatedIn_ a _City_ and a _Country_ respectively. 

**_Tag_ and _Forum_**

A _Person_ has zero or more interests (attribute _hasInterest_) in _Tags_, each interest (instance of entity Tag) can have different types (entity TagClass) that form a hierarchy of types. A person is the moderator of a forum (entity Forum). A forum can have at most one moderator (this is recorded by attribute hasModerator), and can have at least one person as member (indicated by relationship hasMember). It also has a title (attribute title) and date of creation (attribute creationDate). The SNDG schema records the date (attribute joinDate) that the person has joined the forum. A forum can be tagged with zero or more tags that record the topics of interest of the forum. A forum might have at least one published post (entity Post, attribute containerOf). A post has a content, is written in some language and/or is associated with an image (attribute imageFile). Similar to forums, posts are tagged (attribute tag) with zero or more tags. Persons like zero or more posts - the date the person indicated that she likes the post is recorded using the creationDate attribute. People can comment posts where a comment is just a simple text (attribute content). Posts and comments are messages and carry information such as the creation date (attribute creationDate), the browser used (attribute browserUsed) and the IP address (attribute locationIP). Comments can reply to zero or more posts and comments (attribute replyOf).