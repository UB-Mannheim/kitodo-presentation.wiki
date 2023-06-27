# Kitodo.Presentation 

Kitodo.Presentation is a feature-rich framework for building a METS- or IIIF-based digital library. It is part of the Kitodo Digital Library Suite.

Kitodo.Presentation is highly customizable through a user-friendly backend and flexible design templates. Since it is based on the great free and open source Content Management System [TYPO3](https://typo3.org), it integrates perfectly with your website and can easily be managed by editors. Kitodo.Presentation provides a comprehensive toolset covering all requirements for presenting digitized media. It implements international standards such as [IIIF Image API](https://iiif.io/api/image), [IIIF Presentation API](https://iiif.io/api/presentation), [OAI Protocol for Metadata Harvesting](http://www.openarchives.org/OAI/openarchivesprotocol.html), [METS](http://www.loc.gov/standards/mets), [MODS](http://www.loc.gov/standards/mods), [TEI](http://www.tei-c.org), [ALTO](http://www.loc.gov/standards/alto), and can be configured to support any other descriptive XML format using simple XPath expressions. With Kitodo.Presentation you can publish digitized books, manuscripts, periodicals, newspapers, archival materials, audio and video.

For a complete overview of all features, visit the [Kitodo homepage](https://www.kitodo.org/software/kitodopresentation/features).

## Installationsanleitungen

A. Lokale Installation:
1. [Grundinstallation und Systemvoraussetzungen](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Grundinstallation-und-Systemvoraussetzungen)
2. Installation der Erweiterungen: (_eine Option wählen_)  
2a. [Installation Kitodo.Presentation](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation)  
2b. [Installation Kitodo.Presentation mit DFG Viewer als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-als-Beispielanwendung)  
2c. [Installation Kitodo.Presentation mit DFG Viewer und OCR-On-Demand als Beispielanwendung](https://github.com/UB-Mannheim/kitodo-presentation/wiki/Installation-Kitodo.Presentation-mit-DFG-Viewer-und-OCR-On-Demand-als-Beispielanwendung)  

B. Installation mit Docker:
1. [Installation Docker](https://docs.docker.com/engine/install/)
2. Installation wählen: (_eine [Option](https://github.com/UB-Mannheim/kitodo-presentation-docker#select-branch) wählen_)  
2a. [Kitodo.Presentation (newest)](https://github.com/UB-Mannheim/kitodo-presentation-docker#checkout-branch)  
2b. [Kitodo.Presentation (v4.x)](https://github.com/UB-Mannheim/kitodo-presentation-docker/tree/presentation-v4.x#checkout-branch)  
2c. [Kitodo.Presentation (v3.x)](https://github.com/UB-Mannheim/kitodo-presentation-docker/tree/presentation-v3.x#checkout-branch)  
2d. [Kitodo.Presentation (v3.x with DFG Viewer v5.3)](https://github.com/UB-Mannheim/kitodo-presentation-docker/tree/dfg-viewer-5.3#checkout-branch)  
2e. [Kitodo.Presentation (v3.x with DFG Viewer v5.3 with OCR-On-Demand)](https://github.com/UB-Mannheim/kitodo-presentation-docker/tree/dfg-viewer-5.3-ocr#checkout-branch)  


## Vorschau
### DFG Viewer (orig.):
![DFGviewer-orig](https://user-images.githubusercontent.com/43964592/172353773-8ca7351a-40f3-408e-a412-6bd978d7b92f.gif)
[-> As video](https://user-images.githubusercontent.com/43964592/172351982-d058053b-5991-45eb-8fb1-9cdada2b7f71.mp4)

### DFG Viewer (OCR-On-Demand):
![DFGviewer-OCR-On-Demand](https://user-images.githubusercontent.com/43964592/172356175-6950d35b-102b-418e-bb43-90bdc3b924ff.gif)
[-> As video](https://user-images.githubusercontent.com/43964592/172356233-6bff55a2-9977-460b-a7e5-e03eab5a2fb9.mp4)

## METS-Beispiele

* https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaosi/59087/59087.xml
* https://digi.bib.uni-mannheim.de/fileadmin/vl/ubmaosi/59088/59088.xml

Weitere Beispiele von mehr als 15 Institutionen finden Sie [hier](https://github.com/UB-Mannheim/kitodo-presentation/wiki/METS-Examples).

Zum einheitlichen Eintragen von ALTO Links in die METS Dateien, kann man im Repository für [Ground truth and full text for selected prints of German libraries](https://github.com/UB-Mannheim/dach-gt/tree/main/data) Beispiele finden.


## Weiterführende Links
### Presentation
* https://www.kitodo.org/software/kitodopresentation/features
* https://github.com/kitodo/kitodo-presentation
* https://github.com/csidirop/kitodo-presentation/tree/3.3.x-ocr
* https://github.com/UB-Mannheim/kitodo-presentation-docker
* https://github.com/csidirop/kitodo-presentation-docker
* https://extensions.typo3.org/extension/dlf/
* https://packagist.org/packages/kitodo/presentation

### DFG-Viewer
* http://dfg-viewer.de/en/the-project/
* https://github.com/slub/dfg-viewer/
* https://github.com/KIT-SOC4S/dfg-viewer
* https://github.com/csidirop/dfg-viewer/tree/5.3-ocr
* https://extensions.typo3.org/extension/dfgviewer/
* https://docs.typo3.org/p/slub/dfgviewer/5.1/en-us/
* https://packagist.org/packages/slub/dfgviewer


### TYPO3
* TYPO3 allgemein:
  * https://typo3.org/cms/roadmap
  * https://get.typo3.org/version/9.5.20
  * https://wiki.typo3.org/MySQL_configuration
  * https://docs.typo3.org/m/typo3/guide-installation/master/en-us/QuickInstall/Composer/Index.html
  * https://docs.typo3.org/m/typo3/guide-installation/10.4/en-us/Composer/Index.html
* Composer und Extensions:
  * https://extensions.typo3.org/extension/typo3_console/
  * https://docs.typo3.org/p/helhum/typo3-console/7.1/en-us/CommandReference/Index.html
  * https://getcomposer.org/doc/articles/troubleshooting.md
  * https://getcomposer.org/doc/04-schema.md#repositories
  * https://getcomposer.org/doc/articles/aliases.md#branch-alias
* Cache clearing:
  * https://docs.typo3.org/m/typo3/reference-coreapi/main/en-us/ApiOverview/CachingFramework/Architecture/Index.html
  * https://docs.typo3.org/m/typo3/reference-coreapi/main/en-us/ApiOverview/CachingFramework/Developer/Index.html#caching-developer-example
  * https://stackoverflow.com/questions/62515746/typo3-9-clear-cache-for-a-page-id
  * https://stackoverflow.com/questions/66097519/get-current-pageid-in-typo3-v10-4
* Solr in Docker:
  * https://solr.apache.org/guide/solr/latest/deployment-guide/solr-in-docker.html
