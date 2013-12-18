The Social Network Data Generator will create the following files

### Node files

_**comment.csv**_

    id(Long) | creationDate(DateTime) | locationIP(String) | browserUsed(String) | content(String)    

_**forum.csv**_

    id(Long) | title(String) | creationDate(DateTime)    

_**organisation.csv**_

    id(Long) | type({"university", "company"}) | name(String) | url(String)    

_**person.csv**_

    id(Long) | firstName(String) | lastName(String) | gender(String) | birthday(Date) | creationDate(DateTime) | locationIP(String) | browserUsed(String)    

_**place.csv**_

    id(Long) | name(String) | url(String) | type({"city", "country", "continent"})

_**post.csv**_

    id(Long) | imageFile(String) | creationDate(DateTime) | locationIP(String) | browserUsed(String) | language(String) | content(String)

_**tagclass.csv**_

    id(Long) | name(String) | url(String)    

_**tag.csv**_

    id(Long) | name(String) | url(String)    

### Property files

_**person\_speaks\_language.csv**_

    Person.id(Long) | language(Long)    

_**person_email_emailaddress.csv**_

    Person.id(Long) | email(Long)    

### Relationship files

_**comment\\_hasCreator\\_person.csv**_

    Comment.id(Long) | Person.id(Long)    

_**comment_isLocatedIn_place.csv**_

    Comment.id(Long) | Place.id(Long)    

_**comment_replyOf_comment.csv**_

    Comment.id(Long) | Comment.id(Long)    

_**comment_replyOf_post.csv**_

    Comment.id(Long) | Post.id(Long)    

_**forum_containerOf_post.csv**_

    Forum.id(Long) | Post.id(Long)    

_**forum_hasMember_person.csv**_

    Forum.id|Person.id|joinDate    

_**forum_hasModerator_person.csv**_

    Forum.id(Long) | Person.id(Long)    

_**forum_hasTag_tag.csv**_

    Forum.id(Long) | Tag.id(Long)    

_**person_hasInterest_tag.csv**_

    Person.id(Long) | Tag.id(Long)    

_**person_isLocatedIn_place.csv**_

    Person.id(Long) | Place.id(Long)    

_**person_knows_person.csv**_

    Person.id(Long) | Person.id(Long)    

_**person_likes_post.csv**_

    Person.id(Long) | Post.id(Long) | creationDate(DateTime)    

_**person_studyAt_organisation.csv**_

    Person.id(Long) | Organisation.id(Long) | classYear(Integer)    

_**person_workAt_organisation.csv**_

    Person.id(Long) | Organisation.id(Long) | workFrom(Integer)    

_**place_isPartOf_place.csv**_

    Place.id(Long) | Place.id(Long)    

_**post_hasCreator_person.csv**_

    Post.id(Long) | Person.id(Long)    

_**post_hasTag_tag.csv**_

    Post.id(Long) | Tag.id(Long)    

_**post_isLocatedIn_place.csv**_

    Post.id(Long) | Place.id(Long)

_**tagclass_isSubclassOf_tagclass.csv**_

    TagClass.id|TagClass.id    

_**tag_hasType_tagclass.csv**_

    Tag.id(Long) | TagClass.id(Long)    

_**organisation_isLocatedIn_place.csv**_

    Organisation.id(Long) | Place.id(Long)    