# Class Diagram

![class_diagram](https://github.com/lkacoy/webdev-cs5610-project/blob/master/images/project2_classdiagram.png)

Above is the class diagram for my project. I have chosen to create a blogging site for writers to add their content for other people to see. In this diagram, we have a base user class, followed by each type of user. Anonymous users are possible on this site, but our not displayed in this diagram since their information would not be stored.

A BlogWriter can create a Post that will be associated with their username. BlogFollowers can reshare Posts and add Comments to the Posts.  A BlogFollower can reshare many posts and a post can have many shares: this many-many relationship is outline in the Shares class.

BlogWriters can have different statuses based on their level/experience as a writer. This will likely be based on the quantity of Posts they have created. They can also classify their Post under specific topics. More topics will likely be added, but this is a base idea for that class. BlogWriters and BlogFollowers will have the ability to add the topics they are interested in their profiles.

# Sequence Diagram
![sequence_diagram](https://github.com/lkacoy/webdev-cs5610-project/blob/master/images/project2_sequencediagram.png)