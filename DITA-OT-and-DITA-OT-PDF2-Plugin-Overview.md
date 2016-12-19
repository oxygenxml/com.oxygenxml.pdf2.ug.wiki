## DITA-OT

**DITA-OT** is an open-source publishing engine for XML content authored in DITA. It processes a set of **DITA** files and transforms them into various output formats, including:
* HTML5 or XHTML
* PDF
* Eclipse Help
* Java Help

**DITA-OT** has an extensible plug-in mechanism that allows you to add your own transformations and customize the default output.

## DITA-OT PDF plugin

The **DITA-OT** processor comes bundled with several plugins, including the **DITA-OT PDF** plugin. Like **DITA-OT**, the DITA-OT PDF plugin is implemented in Java, Ant, and XSLT.

The DITA to PDF transformation is a multi-step transformation, as you can see in this diagram:
![](https://github.com/radu-pisoi/com.oxygenxml.pdf2.ug/blob/master/pdf2-customization-wiki-topics/images/pdf2_plugin_overview.png)

* **DITA-OT pre-processing steps**

    The pre-processing steps typically run at the beginning of every DITA-OT 
  transformation. At the end, they produce a ``_merged.xml`` file 
  that contains all referenced topics merged into one XML file. You can read more about the pre-processing steps in the [DITA-OT documentation](http://www.dita-ot.org/2.4/dev_ref/DITA-OTPreprocess.html).

* **PDF plugin processing steps**

    The PDF plugin processing phase is a set of steps that convert the ``_merged.xml`` file to a ``topic.fo`` XSL-FO file. 
    These steps are described in the 
    [DITA-OT documentation](http://www.dita-ot.org/2.4/dev_ref/PdfDefault.html).
     
    The most important step is the ``transform.topic2fo.main`` process, which is implemented with an XSLT transformation.
    It processes the ``stage1.xml`` file (an improved version of the merged file that contains 
    DITA elements with additional information for the TOC or index) and produces a ``stage2.fo`` XSL-FO file. 
    This step is important because the majority of PDF customizations are XSLT 
    extensions of this transformation.

* **XSL-FO to PDF step**
    
    This step processes the ``topic.fo`` XSL-FO file and converts it to the final PDF output. 
    There are three XSL-FO processors that you can use for this step:
    * [Apache FOP](https://xmlgraphics.apache.org/fop/) - (This is what we used in our customization)
    * [Antenna House](https://www.antennahouse.com/antenna1/)
    * [RenderX XEP] (http://www.renderx.com/tools/xep.html)

## Technologies to understand before creating your own PDF plugin
There are some technologies that you may want to explore before
starting to create your own PDF customization plugin: 
* **XSLT**

    The majority of the [PDF processing modules](http://www.dita-ot.org/2.4/dev_ref/PdfDefault.html)
    are implemented in XSLT. Also, most of the customizations requires good knowledge of XSLT. See the [XSLT 2.0 specification](https://www.w3.org/TR/xslt20/).
    
* **XSL-FO**

    As you can see in the diagram above, the last step of the PDF transformation
    converts an **XSL-FO** file to **PDF** output. 
        
    Here are some good resources to help you learn about XSL-FO:
    * [XSL, XSL-FO FAQ](http://www.dpawson.co.uk/xsl/sect3/) published on Dave Pawson's site
    * Antenna House [XSL&FO Samples](https://www.antennahouse.com/antenna1/xml-to-xsl-fo-stylesheets/)
    * [XSL Formatting Objects Tutorial](http://www.renderx.com/tutorial.html) published by RenderX
    * [XSL-FO specification](https://www.w3.org/TR/xsl/). 
    
* **DITA-OT PDF plugin**

    You need to understand how the PDF plugin is organized and how to create one.
A good starting point can be found here: [DITA-OT Customizing PDF output](http://www.dita-ot.org/2.4/dev_ref/pdf-customization.html).

    If you have a problem with the PDF transformation, you can browse
or submit a question on the [DITA Users List](https://groups.yahoo.com/neo/groups/dita-users/info).

    Since you are customizing the PDF transformation for DITA documents, 
you may also want to consult the [DITA 1.3 specification](https://www.oxygenxml.com/dita/1.3/specs/).