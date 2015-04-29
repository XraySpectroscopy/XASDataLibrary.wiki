# Next Generation XAFS Data Library

This page is a Work-in-Progress Proposal for how to build a ''Next Generation XAFS Data Library''
The main idea is to allow XAFS Data Library that

 1. facilitate the exchange XAFS spectra, particularly on model compounds, such as found in Model Compound Libraries. 
 1. store and manage multiple spectra, but still easily export to plain ASCII files.
 1. allow users to have public and private libraries of spectra.
 1. make it easy to share sets of XAFS spectra.

To date, [there](http://cars9.uchicago.edu/~newville/ModelLib/search.html) [have](http://ixs.iit.edu/database/) [been](http://x18b.nsls.bnl.gov/data.htm) [several](http://ssrl.slac.stanford.edu/mes/spectra/index.html) Web-based Databases.  While these all organize XAFS spectra on model compounds, they all have shortcomings such as incomplete data, difficulty of adding new data, and incompatible formats.  

The aim here is to create a way to store multiple XAFS spectra in a manner that can be used within
dedicated applications and embedded into existing data processing software with minimal effort.
This will also alleviate many of the problems associated with the current databases.

* [Motivation](Motivation)
* [Implementation Overview](Overview)
  * [Development Code and Data](Overview#development-code-and-data)
  * [Why SQLite](Overview#why-sqlite)
  * [Challenges Using SQL Tables for Numerical Array](Overview#challenges-using-sql-tables-for-numerical-array)
  * [Using JSON to store array data](Overview#using-json-to-store-array-data)
  * [Other Challenges When Using SQLite](Overview#other-challenges-when-using-sqlite)
* [Tables and Database Schema](Schema)
  * [Spectra Table](Schema#spectra-table)
    * [Data storage](Schema#data-storage)
    * [Encoding calculations](Schema#encoding-calculations)
    * [Energy units](Schema#energy-units)
  * [Sample Table](Schema#sample-table)
  * [Crystal_Structure Table](Schema#crystal_structure-table)
  * [Ligand Table](Schema#ligand-table)
  * [Person Table](Schema#person-table)
  * [Citation Table](Schema#citation-table)
  * [Format Table](Schema#format-table)
  * [Suite Table](Schema#suite-table)
  * [Rating Table](Schema#rating-table)
  * [Monochromator and Mode Tables](Schema#monochromator-and-mode-tables)
  * [Beamline and Facility Tables](Schema#beamline-and-facility-tables)
  * [Element and Edge Tables](Schema#element-and-edge-tables)

***

# Supported Low-Level Data Formats

Initially, the principle data format for the XAS Data library will be **Internally Stored, JSON-encoded** data arrays.   Storing data internally has the advantage of preserving the database as a single file.   JSON-encoded arrays have the advantage of being readily useful to many languages and environments.   Alternate internal formats could be allowed, but no such formats are yet identified.   

External data



# Example Queries 

# Programming Interface(s)

# References, External Links

* [XAS Data Interchange format](https://github.com/XraySpectroscopy/XAS-Data-Interchange)
* [Talks from January, 2010 Workshop on HDF5 for Synchrotron Data](http://ftp.esrf.eu/pub/scisoft/HDF5FILES/HDF5_Workshop_2010Jan/)
* [Workshop (April 2011) on Improving Data for XAFS](http://pfwww.kek.jp/Q2XAFS2011/)


