[[images/awag-authors-logos.png]]

## Welcome to the AWAG system GitHub Wiki!

The Animal Welfare Assessment Grid (AWAG) system is the result of collaboration between Public Health England (PHE) and Surrey University Veterinary School.

The purpose of this Wiki is to provide technical information about the system.

If you would like to learn about the research that has motivated the creation of AWAG software, please refer to the following publication:

_Wolfensohn SE, Sharpe S, Hall I, Lawrence S, Kitchen S, Dennis M. (2015) 'Refinement of welfare through development of a quantitative system for assessment of lifetime experience'. Animal Welfare, 24, pp. 139-149._

#### Current status:
Version 4 of the software is now available to download from this repository.

[Releases page](https://github.com/PublicHealthEngland/animal-welfare-assessment-grid/releases)

PLEASE NOTE: The AWAG system is a an 'enterprise' application designed for use in a multi-user environment. It is designed to run on a server with users accessing it via a web browser on their PC, laptop or mobile device. As such, it requires someone with technical knowledge to install and configure, this would usually be someone from an organisation's IT department. If you would like to try the system before installing the full version please contact awag@phe.org.uk to request access to an evaluation version hosted by PHE.

Installation and user guides can be found in the documentation section.

There is also a document explaining how to upgrade from version 3 to 4.

Whilst this version is a fully functional release of the software, development is still ongoing.

#### Technical description of the system:
AWAG is a three-tier computer application with client and server communicating over HTTP using JSON to exchange data.

The middle tier is written in Java Enterprise 7 and is hosted on Glassfish 4 application container.  

Data is stored in a relational database (PostgreSQL v9.3) using ORM to map to the data model.  

The system has been designed to provide both user authentication and authorisation. User authentication is currently provided by connecting to an LDAP-enabled directory. Authorization will use a custom, built-in Access Control List mechanism.

The user interface is web-based and has been built using the AngularJS and Bootstrap frameworks. Once completed, the system will allow quick data entry and visual analysis with the aid of various charts.
