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

## Weiterführende Links

### METS-Beispiele

#### [Georg-Eckert-Institut Braunschweig](https://www.gei.de/)
* http://gei-digital.gei.de/viewer/metsresolver?id=PPN65627140X
* http://gei-digital.gei.de/viewer/metsresolver?id=PPN816659915

Den METS-Link muss man über die PPN selbst erzeugen. Sammlungen: https://gei-digital.gei.de/viewer/index/. Die PPN findet man über "Bibliografische Daten".

#### [TU Braunschweig](https://www.tu-braunschweig.de/ub)
* https://publikationsserver.tu-braunschweig.de/servlets/MCRFileNodeServlet/dbbs_derivate_00047681/mets.xml

Die TU Braunschweig hat nur wenige Sammlungen. Über https://publikationsserver.tu-braunschweig.de/content/collections/childrens_books.xml findet man digitalisierte Kinderbücher. Teilweise sind diese nur als PDF online, aber ansonsten ist auch ein METS-Link dabei, allerdings anscheinend nicht immer (https://nbn-resolving.org/urn:nbn:de:gbv:084-20292) und das METS ist eventuell unbrauchbar.

#### [UB Freiburg](https://www.ub.uni-freiburg.de/)
* http://dl.ub.uni-freiburg.de/diglit/gobeo1647/mets

#### [SUB Göttingen](https://sub.uni-goettingen.de/)
* https://gdz.sub.uni-goettingen.de/mets/PPN001458469.mets.xml

Weitere für Göttingen über die Sammlung, z. B. VD17 https://gdz.sub.uni-goettingen.de/collection/vd17-mainstream, dort Werk auswählen. Den METS-Link findet man bei "Export".

### Presentation
* https://www.kitodo.org/software/kitodopresentation/features
* https://github.com/kitodo/kitodo-presentation
* https://github.com/csidirop/kitodo-presentation/tree/3.3.x-ocr
* https://github.com/UB-Mannheim/kitodo-presentation-docker
* https://github.com/csidirop/kitodo-presentation-docker
* https://extensions.typo3.org/extension/dlf/

### DFG-Viewer
* http://dfg-viewer.de/en/the-project/
* https://github.com/slub/dfg-viewer/
* https://github.com/KIT-SOC4S/dfg-viewer
* https://github.com/csidirop/dfg-viewer/tree/5.3-ocr
* https://extensions.typo3.org/extension/dfgviewer/
* https://docs.typo3.org/p/slub/dfgviewer/5.1/en-us/


### TYPO3
* https://typo3.org/cms/roadmap
* https://get.typo3.org/version/9.5.20
* https://wiki.typo3.org/MySQL_configuration
* https://docs.typo3.org/m/typo3/guide-installation/master/en-us/QuickInstall/Composer/Index.html 
* https://docs.typo3.org/m/typo3/guide-installation/10.4/en-us/Composer/Index.html
* https://extensions.typo3.org/extension/typo3_console/
* https://docs.typo3.org/p/helhum/typo3-console/7.1/en-us/CommandReference/Index.html
* https://getcomposer.org/doc/articles/troubleshooting.md
* https://getcomposer.org/doc/04-schema.md#repositories
* https://getcomposer.org/doc/articles/aliases.md#branch-alias
