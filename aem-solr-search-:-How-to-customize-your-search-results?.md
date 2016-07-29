This project is basically an add-on package on top of [aem-solr-search](http://www.aemsolrsearch.com/) (headwire Inc.) that not only shows how the the AEM and Solr Integration actually works, it also includes how to add and customize the relevancy to your search results and make the search results more meaningful and presentable.

# Requirements
* Java 7 or greater
* Adobe AEM 6.1 or greater (with the Geometrixx Media Site)
* Maven 3.2.x
* aem-solr-search (https://github.com/headwirecom/aem-solr-search)
* ACS Commons Package (https://github.com/Adobe-Consulting-Services/acs-aem-commons)

# Indexing to Solr
You can refer the following to index the documents to Solr.
https://github.com/headwirecom/aem-solr-search/blob/master/README.md

## Apache Solr Configurations
The aem-solr-search provide the solr configuration files, which can be modified based on your requirements. The Solr contains the schema.xml that can be modified based on the documents that you want to index. Each document has fields that can be predefined in your solr’s schema.xml.

- [schema.xml](https://github.com/headwirecom/aem-solr-search/blob/master/aemsolrsearch-vagrant/solr-home/configsets/geomtrixx/conf/schema.xml)
- [solrconfig.xml](https://github.com/headwirecom/aem-solr-search/blob/master/aemsolrsearch-vagrant/solr-home/configsets/geomtrixx/conf/solrconfig.xml)

## New Search Controller
The aem-solr-search includes the search controller that includes all the widgets that we can include on any web page.

Referring the Search Controller Widgets, you can define your own search controller with your own customized widgets.

For an example, you can refer a [new Search Controller](https://github.com/DevDh/aemsolrsearch-sample/tree/master/ui.apps/src/main/content/jcr_root/apps/aemsolrsearch-sample/components/search/samplesearchcontroller), defined as below:

![new-searchcontroller](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/new-searchcontroller.png)

sling:resourceSuperType="aemsolrsearch/components/ajax-solr/searchcontroller"

The above search controller is provided by the aem-solr-search project itself, and we can inherit this search controller.

## Rendering the search results

ui.apps: In this project, this module provides an example of how to extend aem-solr-search's search controller and how to modify/customize the search results cards based on the requirements.

### Reference code:
You can reference the code of [search results widget](https://github.com/DevDh/aemsolrsearch-sample/blob/master/ui.apps/src/main/content/jcr_root/apps/aemsolrsearch-sample/components/search/samplesearchcontroller/widgets/searchresults_widget.jsp). The search results card are the templates of how your search results will get rendered. Based on your search results data, you can define the search results card templates accordingly.

### Code Snippet for search results card

![searchresults-card](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/searchresults-card.png)

### Handling the image rendering
For the search results containing the images, the code example above is utilizing the Named Transform Image Servlet  that comes with the ACS Commons Package to cover the search result card space.

### Example related configurations:
![Image Transformation Factory](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/NamedFactory.png)
![Image Configurations](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/NamedImageConfig.png)

### Search Results
While installing and running aemsolrsearch-sample with the sample data using Running An Example steps, this is how the search results get rendered:
![Search Results](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/searchresults-beforerelevancy.png)

# Improve the Search Relevancy
Referring the Apache Solr's [solrconfig.xml](https://github.com/headwirecom/aem-solr-search/blob/master/aemsolrsearch-vagrant/solr-home/configsets/geomtrixx/conf/solrconfig.xml), you can define your own request handler to define how you want to score or boost your search results to improve the relevancy.

In our example, we have added a new request handler in [solrconfig.xml](https://github.com/headwirecom/aem-solr-search/blob/master/aemsolrsearch-vagrant/solr-home/configsets/geomtrixx/conf/solrconfig.xml) and defined the boost on non-empty body field:
![request handler](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/requestHandler-solrconfigXml.png)

### Search Results after boosting
Here is the how the search results would render:
![Improved Search Results](https://github.com/DevDh/aemsolrsearch-sample/blob/master/screenshots/relevantsearchresults.png)

## Some Important Links

The source code of aem-solr-search is available on github:<br>
https://github.com/headwirecom/aem-solr-search

The related source code is available on Github<br>
https://github.com/DevDh/aemsolrsearch-sample

To learn more about designing the solr schema:<br>
https://wiki.apache.org/solr/SchemaXml

To learn more about solrconfig.xml<br>
https://cwiki.apache.org/confluence/display/solr/Configuring+solrconfig.xml


#For More Information

Send an email to pd@headwire.com.
