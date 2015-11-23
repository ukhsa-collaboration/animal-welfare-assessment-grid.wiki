[[images/awag-authors-logos.png]]

## Welcome to the AWAG system GitHub Wiki!

The Animal Welfare Assessment Grid (AWAG) system is the result of collaboration between Public Health England and Surrey University Veterinary School.

The purpose of this Wiki is to provide technical information about the system.

If you would like to learn about the research that has motivated the creation of AWAG, please browse to the Surrey University Veterinary School project website (link here).

#### Current state:
AWAG is still being worked on. As soon as we decide it is ready to be published, we will make the code available here and add more information. Watch this space!

#### Technical description of the system:
AWAG is a three-tier computer application with client and server communicating over HTTP using JSON to exchange data.

The middle tier is written in Java Enterprise 7 and is hosted on Glassfish 4 application container.  

Data is stored in a relational database (PostgreSQL v9.3) using ORM to map to the data model.  

The system has been designed to provide both user authentication and authorisation. User authentication is currently provided by connecting to an LDAP-enabled directory. Authorization will use a custom, built-in Access Control List mechanism.

The user interface is web-based and has been built using the AngularJS and Bootstrap frameworks. Once completed, the system will allow quick data entry and visual analysis with the aid of various charts.
