Folgend werden die in Zeta verwendeten Technologien erklärt und eingeordnet.

* [(Ace (Brace)](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#ace-editor-brace)
* [Webpack](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#webpack)
* [Node.js](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#node.js)
* [NPM](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#NPM)
* [Yarn](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#Yarn)
* [Bower](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#Bower)
* [Polymer](https://github.com/Zeta-Project/yzeta/wiki/Zeta-Technologien#Polymer)

## Ace-Editor (Brace)
Ace (Ajax.org Cloud9 Editor) ist ein einbettbarer open source Code-Editor für JavaScript- und Web-Anwendungen, welcher neben einer Vielzahl von Features vor allem Autovervollständigung und Syntax Highlighting für über 100 Sprachen bietet. Brace ist dabei eine browserify kompatible Variante des Ace-Editors.
Im Zeta Projekt wird brace zur Definition der DSL’s im Zeta Code-Editor (DSL-Editor) verwendet. Aufgrund von Kompatibilitätsproblemen mit Webpack konnte hier nicht direkt der Ace-Editor verwendet werde.
## Webpack
Webpack ist ein Modul-Packer, der JavaScript-Dateien für die Nutzung im Browser zu einer oder wenigen Dateien (js-Bundles) bündelt. Mit entsprechenden Plug-ins können neben JavaScript-Dateien auch Elemente wie HTML,CSS oder SVG Dateien konvertiert werden. Die Standardbezeichnung der Konfigurationsdatei lautet webpack.config.js. Webpack erfordert allerdings die Installation von Node.js. Wichtig ist dabei zubeachten, dass es einen wesentlichen Unterschied zwischen Modul-Packern und Modul-Ladern. Während Module loader Werkzeuge Module erst zur Laufzeit laden, packen module packer die Module bevor sie im Browser geladen werden. Ähnliche Technologien sind Gulp, Grunt oder node-browserify.
## Node.js
Node.js ist kein Framework oder Bibliothek, sondern eine auf der JavaScript-Engine V8 basierende Server-Seitige Laufzeitumgebung. Node.js wird hauptsächlich zur Entwicklung von skalierbaren Netzwerkanwendungen eingesetzt. Durch Node.js wird ermöglicht Server-Seitig mit JavaScript zu entwickeln. Da JavaScript eine Ereignisgesteuerte Architektur vorgibt, is Node.js im Verhältnis zu vergleichbaren Technologien schlank und effizient. 
## NPM
NPM ist ein Paketmanager zur Verwaltung von Modulen für node.js, so auch der Name (Node Package Manager). In den letzten Jahren hat sich NPM allerdings zu einem weit verbreiteten Standard in der JavaScript-Welt entwickelt. Das NPM Repository gilt mittlerweile laut Aussage von Node.js als weltweit größtes Ökosystem für OSS-Bibliotheken. Eine vergleichbare Technologie ist z.B. Maven, ein Paketmanager für Java.
## Yarn


## Browserify

## Es 6 modules
## Yarn
## Bower
## Polymer

