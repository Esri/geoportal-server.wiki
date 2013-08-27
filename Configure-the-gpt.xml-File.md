**IMPORTANT:** This topic pertains to the [[Installation Tutorials|https://github.com/Esri/geoportal-server/wiki/Installation#installation-tutorials-for-test-instances]] for quickly setting up a Geoportal Server test instance.  Please see the [[Installation]] topic for thorough information about configuring the gpt.xml file.

### Instructions
Change to the <code>/usr/local/tomcat6/webapps/geoportal/WEB-INF/classes/gpt/config</code> directory to find the <code>gpt.xml</code> file.

Open the <code>gpt.xml</code> file in vi and make the edits shown in the table below.

![geoportal_code_gpt](https://f.cloud.github.com/assets/2165042/1035982/0b6f9400-0f34-11e3-83aa-4604ac41d8a3.png)

**Note:** Be sure to pay attention to indentation when commenting out sections.


----

Next Step: [[Install the JDBC .jar Files]]

----
<nowiki><<</nowiki>[[How to Set Up an Esri Geoportal Server on Linux]] | [[Perform Preinstallation Computer Setup]] | [[Set Up Systemwide Environment Variables]] | [[Install PostgreSQL 9.1.2]] | [[Install Apache Tomcat 6]] | [[Install Esri Geoportal Server]] | [[Configure geoportal User and Schema in the PostgreSQL Database]] | [[Deploy the Geoportal Web Application]] | [[Configure the gpt.xml File]] | [[Install the JDBC .jar Files]] | [[Log In to the Geoportal]] | [[Register ArcGIS for Server with the Geoportal]]<nowiki>>></nowiki>