# Glossary

_Please keep alphabetical order while editing._

# 1. Functional Requirements

## 1.1 User Requirements

* ### 1.1.1 User Profile

    * **1.1.1.1** All users shall be able to use all features of the application.

* ### 1.1.2 Platforms

    * ### 1.1.2.1 Modeling Editor

        * **1.1.2.1.1** Users shall be able to create new goal nodes and links from toolbar at the left side of the screen.
        * **1.1.2.1.2** Users shall be able to use linking methods for connecting nodes, with the ability to define link attributes such as type and direction.
        * **1.1.2.1.3** Users shall be able to use advanced layout options for positioning and arranging nodes and links, such as hierarchical and directional layouts.
        * **1.1.2.1.4** Users shall be able to use interactive editing features such as drag-and-drop.
        * **1.1.2.1.5** Users shall be able to use interactive editing features such as copy-and-paste.
        * **1.1.2.1.6** Users shall be able to use interactive editing features such as undo/redo.

    * ### 1.1.2.2 Dashboard

        * **1.1.2.2.1** After creating a node or link, users shall be able to click on it to open a dashboard on the left side of the screen.
        * **1.1.2.2.2** Users shall be able to edit the attribute values of these links by clicking on the link and accessing the appropriate input field in the dashboard.

    * ### 1.1.2.3 Canvas

        * **1.1.2.2.1** Users shall be able to drag and drop goal nodes and links onto the canvas and relocate them as needed.
        * **1.1.2.2.2** Users shall be able to collapse or expand individual nodes or groups of nodes in the diagram to simplify and focus their view.
        * **1.1.2.2.3** Users shall be able to expand a collapsed node or group by clicking on its icon or symbol to reveal its contents.
        * **1.1.2.2.4** Users shall be able to toggle the state of a collapsed node or group, such as by double-clicking on its icon or symbol or using a keyboard shortcut.

    * ### 1.1.2.4 Export

        * **1.1.2.4.1** Users shall be able to export diagrams to JSON, .svg and .png format.
        * **1.1.2.4.2** The editor shall provide users with a mechanism for opening a file dialog and selecting a file location for saving or loading.

    * ### 1.1.2.5 Finding Solution

        * **1.1.2.5.1** Users shall be able to find a solution to their goal models by clicking a button.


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
     * **1.1.2.1.8** The goal node and link types shall be clearly labeled and distinguishable in the dropdown.
     * **1.1.2.1.9** Nodes shall be resizable and have a minimum and maximum size.
     * **1.1.2.1.10** Nodes shall have a default color and shape.
     * **1.1.2.1.11** Nodes shall have a label that can be edited by users.
     * **1.1.2.1.12** Links shall have a tooltip that displays the link type and associated attribute value (e.g., cost, value, risk).
     * **1.1.2.1.13** The editor shall provide users with informative tooltips and status messages to help them understand the different features and actions.


* ### 1.2.2.2 Dashboard

     * **1.2.2.2.1** The dashboard shall allow users to set the attributes of the goal node or link they have selected.
     * **1.2.2.2.2** The dashboard shall be well-organized and easy to navigate, with clear labels and input fields for each attribute.
     * **1.2.2.2.3** The dashboard shall allow users to cancel or save their changes and close the dashboard.
     * **1.2.2.2.4** The dashboard shall have a clear and intuitive layout that is consistent across all node and link types.
     * **1.2.2.2.5** The dashboard shall support real-time validation of user input and provide informative error messages.
     * **1.2.2.2.6** The dashboard shall provide users with a clear and concise explanation of the meaning and impact of each link attribute.


* ### 1.2.2.3 Canvas

     * **1.2.2.3.1** The canvas shall be resizable to accommodate larger or more complex goal models.
     * **1.2.2.3.2** The canvas shall support panning and zooming to allow users to navigate the model.
     * **1.2.2.3.3** The canvas shall provide visual feedback to users when nodes or links are being dragged or resized.
     * **1.2.2.3.4** The canvas shall support multiple selection of nodes and links and allow users to move or delete them in batches.
     * **1.2.2.3.5** The canvas shall provide a mechanism for selecting and highlighting a path in the model.
     * **1.2.2.3.6** For "positive cost", "negative cost", "value", and "risk" links, the attribute value shall be displayed as a number in the middle of the arrow that represents the link.
     * **1.2.2.3.7** Collapsed nodes or groups shall be represented by a compact icon or symbol that indicates their type and status, such as a plus sign or a triangle.
     * **1.2.2.3.8** Collapsed nodes or groups shall retain their original position and connections in the diagram, and their icons or symbols shall be positioned appropriately.
     * **1.2.2.3.9** Collapsed nodes or groups shall be visually distinct from other nodes and links in the diagram, such as by using a different color or style.

* ### 1.2.2.4 Export

     * **1.2.2.4.1** The editor shall provide users with a mechanism for opening a file dialog and selecting a file location for saving or loading.

* ### 1.2.2.5 Finding Solution 

     * **1.2.2.5.1** The editor shall use an external optimization tool, which is OptiMathSat, to find an optimal solution to the goal model provided by users.
     * **1.2.2.5.2** The editor shall produce a solution, if any exists, after users click "optimize" button.
     * **1.2.2.5.3** The editor shall point out the optimal solution in the goal model after optimization process ends. Nodes which are part of the solution will be highlighted as green and other nodes will be highlighted as red.
     * **1.2.2.5.4** The editor shall provide users with error or success notifications after users click the "optimize" button.
     * **1.2.2.5.5** The editor shall allow users to customize the optimization criteria and constraints.

# 2. Non-Functional Requirements

## 2.1 Availability & Accessibility

* **2.1.1** The system shall work across different platforms and devices, including different versions of desktop browsers.
* **2.1.2** The system language shall be English.  
* **2.1.3** The system shall support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.  

## 2.2 Performance

* **2.2.1** The tool shall be capable for high performance and scalability, with the ability to handle large and complex diagrams with ease.