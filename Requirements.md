# Glossary

_Please keep alphabetical order while editing._

# 1. Functional Requirements

## 1.1 User Requirements

* ### 1.1.1 User Profile

    * **1.1.1.1** All users shall be able to use all features of the application.

* ### 1.1.2 Platforms

    * ### 1.1.2.1 Modeling Editor

        * **1.1.2.1.1** Users shall be able to create goal nodes, with the ability to assign a cost or value to goals.
        * **1.1.2.1.2** Users shall be able to use linking methods for connecting nodes, such as directed and undirected links, with the ability to define link attributes such as type and direction.
        * **1.1.2.1.3** Users shall be able to use advanced layout options for positioning and arranging nodes and links, such as hierarchical and directional layouts.
        * **1.1.2.1.4** Users shall be able to use interactive editing features such as drag-and-drop, copy-and-paste, and undo/redo.

    * ### 1.1.2.2 Export

        * **1.1.2.2.1** Users shall be able to export diagrams to JSON, .svg and .png format.


## 1.2 System Requirements

### 1.2.1 Platforms

* ### 1.2.2.1 Modeling Editor

     * **1.2.2.1.1** The editor shall allow users to create models using a drag-and-drop interface, with the ability to add and delete nodes and edges.
     * **1.2.2.1.2** The editor shall allow users to edit existing models, including adding or deleting nodes and edges, changing node properties, and modifying edge properties.
     * **1.2.2.1.3** The editor shall display the model in a clear and easy-to-understand way, with appropriate visual cues such as colors, shapes, and labels.
     * **1.2.2.1.4** The editor shall be able to integrate with optimization tools such as OptiMathSAT to find optimal solutions to the models, and display the results in a user-friendly way.
     * **1.2.2.1.5** The editor shall have the ability to recommend the optimal or minimum-cost path between nodes in the model.
     * **1.2.2.1.6** The editor shall allow users to add and modify node and edge properties, such as cost, value, label, and other attributes.
     * **1.2.2.1.7** The editor shall save current version of the user's model in the local storage of the browser for later use.

# 2. Non-Functional Requirements

## 2.1 Availability & Accessibility

* **2.1.1** The system shall work across different platforms and devices, including different versions of desktop and mobile browsers.
* **2.1.2** The system language shall be English.  
* **2.1.3** The system shall support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.  

## 2.2 Performance

* **2.2.1** The tool shall be capable for high performance and scalability, with the ability to handle large and complex diagrams with ease.