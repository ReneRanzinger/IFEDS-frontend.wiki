# Aim
Aim of the project is the creation of a web database system for the archival and sharing of experimental data in form of files. In difference to most systems that have well defined databases that store all information in the database (e.g. all data points) this system will concentrate on the archival and sharing of files and essential metadata. Data submission is performed in a private/authenticated mode requiring users to login for data submission. In addition, there is public interface that allows browsing of data without a login requirement. The system will be developed as an open source project allowing other groups to install, run and customize the system for their own group/institutes.

# Architecture
The following diagram summarizes the suggested architecture of the system. It consists of two independent web applications that communicate with each other using RESTful web services.

![Architecture](https://github.com/ReneRanzinger/IFEDS-frontend/blob/master/doc/architecture.png) 

# Public data access
## Start/Overview page
This webpage is the entry point to the system and list all available data sets and some key information. Similar to the [GlycoStore](https://www.glycostore.org/collections) frontpage. Each of the data sets has a link to the individual data set details page (see below).

## Data set details page
The page lists the files associated to the data set and essential metadata about the collection:
* Dataset name
* Provider
  * Name
  * Group 
  * Department
  * Institute/Company
  * URL
  * Contact
* Sample
  * Sample type
  * Sample description (list of key value pairs with links)
* Experiment
  * Experiment type
  * Description of the experiment
* Data files
  * File for download / link to external resource
  * Description
  * Data type
* Papers
* Keywords
* Funding source and grant number
* Links to related data sets

# Private submission system
In the first version the account management system functionality will be restricted to a simplified version:
* Login
* Logout

## Dashboard
After login user arrives at his personal dashboard. From here he can go to the sample and dataset management or create new samples or datasets.

## Sample management

A webpage to manage the samples:
* By default, a list of user samples is shown
* Possible to add new samples
  * Sample type
  * Sample description (list of key value pairs with links)
* Possible to edit samples

## Dataset management
A webpage to manage the datasets:
* By default, a list of user datasets is shown
* Possible to add new dataset
  * Add name and description
  * Select a sample
  * Add experimental description
  * Add papers, keyword, Funding source and grant number, Links to related data sets
* Possible to edit datasets
* Add files

# Curated datatypes
Funding source: 
* Name
* Abbreviation
* URL

Keyword: 
* Name
* Description
* URL (optional)

Experiment type: 
* Name
* Description
* URL (optional)

Sample type: 
* Name
* Description
* URL (optional)

Data type:
* Name
* Description
* URL (optional)

Sample descriptors (Keys):
* Name
* Description
* URL
* Namespace
* Link pattern
