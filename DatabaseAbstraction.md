**Cleared for editing**

The goal of this page is to determine how the database abstraction is achieved.

# Motivation
The 2martens Web Platform should be compatible to most relational database systems (achieved via ORM of Doctrine). Furthermore it should be compatible to MongoDB (achieved via ODM of Doctrine). The question is how it can be compatible to both forms of databases (relational and No-SQL) at the same time? How to configure the connections via web interface? How to handle initial database set-up in case of relational databases?
Do we need duplicate classes for each model (one for ORM and one for ODM)?