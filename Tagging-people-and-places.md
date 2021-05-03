# What you'll need
* The XML file of the chapter/text portion you're going to tag, such as https://github.com/usaybia/usaybia-data/blob/master/data/texts/tei/lhom-ar-15.xml. If you don't already have a dedicated GitHub branch for your tagging, please ask for one. 
* This file containing URIs of the persons who, according to the LHOM index, should appear in each section: https://github.com/usaybia/usaybia-data/blob/master/data/texts/tei/lhom-person-list.xml
* [Visual Studio Code](https://code.visualstudio.com/) installed on your computer.
* The Usaybia.net plugin (foked from TEI Publisher) for tagging people and places. **Important: Please uninstall the general (marketplace) TEI Publisher plugin before installing this.** Download it by clicking on https://github.com/usaybia/tei-publisher-vscode/raw/master/tei-publisher-vscode-1.0.0.vsix (or go [here](https://github.com/usaybia/tei-publisher-vscode/blob/master/tei-publisher-vscode-1.0.0.vsix) if that doesn't work). Then in VS Code, click the Extensions button > ... > Install from VSIX and select the file you downloaded. (See screenshot.) You may have to reload VS Code before it will be active.

# What is tagging? 
The idea is to link the names of persons and places to the URIs identifying them, by surrounding them with XML elements, such as `<persName ref="https://usaybia.net/person/578">الأشعث بن قيس بن معدي كرب </persName>`