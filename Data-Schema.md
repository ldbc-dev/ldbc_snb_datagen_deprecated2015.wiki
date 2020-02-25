The data schema of a benchmark defines the structure of the data generated in terms of entities,
their relationships and their attributes. In the case of the DBGEN, the dataset generated represents a snapshot of the activity of a social network for a period of time. The following figure describes the schema of the data generated using UML.

![Data Schema UML](https://raw.github.com/wiki/ldbc/ldbc_socialnet_bm/images/schema.png)
# Entities

## **City**
City is a sub-class of a Place, and represents a city of the real world. City entities are used to specify where persons leave, as well where organizations such as universities operate.

## **Comment**
Comment is a sub-class of a Message, and represents a comment of a person to an existing message. Comment represent the messages people write to answer the posts or other comments published by people in a social network.

### Attributes
* content: Contains the textual content of the comment.

## **Company**
Company is a sub-class of an Organization, and represents a company where persons work.

## **Continent**
Continent is a sub-class of a Place, and represents a continent of the real world.

## **Country**
Continent is a sub-class of a Place, and represents a country of the real world.

## **Forum**
Forum represents a group where persons join and post messages about a topic.

### Attributes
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
Tag represents a topic or a concept. Tags are used to specify the topics of forums and posts, as well as the topics which a person is interested in.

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

## **hasTag[Message->Tag]**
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
###Attributes
*  creationDate: The date when the relation was established.

## **likes[Person->Message]**
A directed relationship used to model the likes of persons to posts.

### Attributes
*  creationDate: The date when the like was issued.

## **replyOf[Comment->Message]**
A directed relationship used to model the comments that reply a message.

## **studyAt[Person->University]**
A directed relationship used to model where people has studied.

### Attributes
*  classYear: The year when the person finished the studies in the university.

## **workAt[Person->Company]**
A directed relationship used to model the companies where the person has worked.

### Attributes
*  workFrom: The year from which the person has been working in the company.

