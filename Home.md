[[images/awag-authors-logos.png]]

### Welcome to the AWAG system GitHub Wiki!

The Animal Welfare Assessment Grid (AWAG) system is the result of collaboration between Public Health England (PHE) and Surrey University Veterinary School.

The purpose of this Wiki is to provide technical information about the AWAG software system.  If you would like to learn about the research that motivated the creation of the AWAG software, please refer to the following publication:

_Wolfensohn SE, Sharpe S, Hall I, Lawrence S, Kitchen S, Dennis M. (2015) 'Refinement of welfare through development of a quantitative system for assessment of lifetime experience'. Animal Welfare, 24, pp. 139-149._

***

#### Background

Development of the AWAG software started in 2014 with the aim of producing a tool that could be used to help implement the matrix-based animal welfare assessment system described in the paper above.  In order to support the wider adoption of this approach, the software has been made available to the wider community via this GitHub page.

***

#### Use

The AWAG software is an open source project [freely available for anyone to download](https://github.com/PublicHealthEngland/animal-welfare-assessment-grid) and use.  In return, it is hoped that those using the software will provide feedback and ideas to help improve the software and develop it further. 

PLEASE NOTE: The AWAG system is an 'enterprise' application designed for use in a multi-user environment. It is designed to run on a server with users accessing it via a web browser on their PC, laptop or mobile device. As such, it requires someone with technical knowledge to install and configure. This would usually be someone from an organisation's IT department.

***

#### Current Status

Version 6 of the software, largely funded by a grant received from the NC3Rs, is now available to download from this repository:

[Releases page](https://github.com/PublicHealthEngland/animal-welfare-assessment-grid/releases)

Installation and user guides can be found in the [documentation](https://github.com/PublicHealthEngland/animal-welfare-assessment-grid/tree/master/documentation) section. There is also a document explaining how to upgrade from version 4 to 5 and from version 5 to 6.

If you have any questions related to the software please email awag@phe.gov.uk

***

#### Future development and road map

Since delivery of the initial release, ongoing development of the AWAG software is dependent on further funding becoming available or contributions from other developers in the community. In 2018 the project was awarded funding from the NC3Rs as part of their [CRACK IT funding](https://www.nc3rs.org.uk/development-and-evaluation-animal-welfare-assessment-grid-awag) programme.  The funded project completed in January 2020 and developed the tool by:

* Improving the ease of installation and setup of the software, making it more accessible for individual users and small companies.
* Updating the user interface to ensure maximum usability and an intuitive, user friendly layout.
* Streamlining the data entry to ensure it is quick and easy to upload data from large studies, by incorporating bulk import of data and enabling bulk entry for groups within studies.
* Exploiting the interoperability of the system to enable interaction with existing animal information management systems to avoid users duplicating the data input on other systems.

We continue to seek further funding opportunities to help maintain the software and disseminate the new version more widely.  

***

#### Technical description of the system:
AWAG is a three-tier computer application with client and server communicating over HTTP using JSON to exchange data.

The middle tier is written in Java Enterprise 7 and is hosted on Payara 5+ application container.  

Data is stored in a relational database (PostgreSQL v12) using ORM to map to the data model.  

The system has been designed to provide both user authentication and authorisation. User authentication is currently provided by connecting to an LDAP-enabled directory. Authorization will use a custom, built-in Access Control List mechanism.

The user interface is web-based and has been built using the AngularJS and Bootstrap frameworks. Once completed, the system will allow quick data entry and visual analysis with the aid of various charts.

***

#### Get involved

The AWAG team welcomes contributions from the wider community to help shape the future development of the software. You can share your ideas, feedback and questions using one of the following channels:

To report a bug, suggest an enhancement, request help or ask any other question use the [GitHub issue tracker](https://github.com/PublicHealthEngland/animal-welfare-assessment-grid/issues)

Or alternatively you can email the team directly on: awag@phe.gov.uk