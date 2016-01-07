[[images/awag-authors-logos.png]]

## Welcome to the AWAG system GitHub Wiki!

The Animal Welfare Assessment Grid (AWAG) system is the result of collaboration between Public Health England and Surrey University Veterinary School.

The purpose of this Wiki is to provide technical information about the system.

If you would like to learn about the research that has motivated the creation of AWAG software, please refer to the following publication:

_Wolfensohn SE, Sharpe S, Hall I, Lawrence S, Kitchen S, Dennis M. (2015) 'Refinement of welfare through development of a quantitative system for assessment of lifetime experience'. Animal Welfare, 24, pp. 139-149._

#### Current status:
Version 2 of the software is now available to download from this repository.

Installation and user guides can be found in the documentation section.

Whilst this version is a fully functional release of the software, development is still ongoing. This release uses Active Directory authentication for system logins, though basic system user authentication is also available.  Full Access Control List functionality and a user management module will be included in the next release.

#### Technical description of the system:
AWAG is a three-tier computer application with client and server communicating over HTTP using JSON to exchange data.

The middle tier is written in Java Enterprise 7 and is hosted on Glassfish 4 application container.  

Data is stored in a relational database (PostgreSQL v9.3) using ORM to map to the data model.  

The system has been designed to provide both user authentication and authorisation. User authentication is currently provided by connecting to an LDAP-enabled directory. Authorization will use a custom, built-in Access Control List mechanism.

The user interface is web-based and has been built using the AngularJS and Bootstrap frameworks. Once completed, the system will allow quick data entry and visual analysis with the aid of various charts.
