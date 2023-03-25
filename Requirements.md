# Glossary

* **Attribute:** A characteristic or property of a node or link in the goal model.
* **Canvas:** The area where users create and edit the goal model.
* **Cost:** The amount of resources or effort required to achieve a goal.
* **Dashboard:** The interface that allows users to view and modify the attributes of nodes and links.
* **Drag-and-drop:** The method used to create and edit nodes and links by selecting and moving them with a mouse.
* **Exclusion link:** A link that indicates that the two connected nodes cannot be achieved at the same time.
* **Goal node:** The node that represents the overall goal of the model.
* **Label:** The text displayed on a node or link to indicate its purpose or value.
* **Link:** The connection between two nodes that represents a relationship or dependency.
* **Model:** The visual representation of the goal model created by the editor.
* **Node:**  A component of the goal model that represents a task, objective, or dependency.
* **Optimization tool:** A software tool used to find an optimal solution to the goal model.
* **Positive cost contribution link:** A link that indicates a positive relationship between the cost of achieving a goal and the value of the goal.
* **Precedence link:** A link that indicates that one task or objective must be completed before another.
* **Refinement link:** A link that indicates that one node is a more detailed version of another.
* **Resizable:** The property of a node that allows it to be resized by users.
* **Solution criteria:** The criteria used to determine the optimal solution to the goal model.
* **Storage:**The location where the editor saves the current version of the user's model for later use.
* **Tooltip:** The information displayed when users hover over a link.
* **Value:** The benefit or outcome of achieving a goal.
* **Visual cues:** The use of color, shape, and label to visually distinguish between nodes and links with different characteristics.
* **Zooming:** The ability to change the scale of the goal model displayed on the canvas.



# 1. Functional Requirements

## 1.1 User Requirements

* ### 1.1.1 User Profile

    * **1.1.1.1** All users shall use all features of the application.

* ### 1.1.2 Platforms

    * ### 1.1.2.1 Modeling Editor

        * **1.1.2.1.1** Users shall create new goal nodes and links from the toolbar on the left side of the screen.
        * **1.1.2.1.2** Users shall use linking methods for connecting nodes, with the ability to define link attributes such as type and direction.
        * **1.1.2.1.3** Users shall use advanced layout options for positioning and arranging nodes and links, such as hierarchical and directional layouts.
        * **1.1.2.1.4** Users shall use interactive editing features such as drag-and-drop.
        * **1.1.2.1.5** Users shall use interactive editing features such as copy-and-paste.
        * **1.1.2.1.6** Users shall use interactive editing features such as undo/redo.

    * ### 1.1.2.2 Dashboard

        * **1.1.2.2.1** After creating a node or link, users shall click on it to open a dashboard on the left side of the screen.
        * **1.1.2.2.2** Users shall edit the attribute values of these links by clicking on the link and accessing the appropriate input field in the dashboard.

    * ### 1.1.2.3 Canvas

        * **1.1.2.2.1** Users shall drag and drop goal nodes and links onto the canvas and relocate them as needed.
        * **1.1.2.2.2** Users shall collapse or expand individual nodes or groups of nodes in the diagram to simplify and focus their view.
        * **1.1.2.2.3** Users shall expand a collapsed node or group by clicking on its icon or symbol to reveal its contents.
        * **1.1.2.2.4** Users shall toggle the state of a collapsed node or group, such as by double-clicking on its icon or symbol or using a keyboard shortcut.

    * ### 1.1.2.4 Export

        * **1.1.2.4.1** Users shall export diagrams to JSON, .svg, .png and .smt format.
        * **1.1.2.4.2** The editor shall provide users with a mechanism for opening a file dialog and selecting a file location for saving or loading.

    * ### 1.1.2.5 Finding Solution

        * **1.1.2.5.1** Users shall find a solution to their goal models by clicking a button.


## 1.2 System Requirements

### 1.2.1 Platforms

* ### 1.2.2.1 Modeling Editor

     * **1.2.2.1.1** The editor shall create nodes and different types of links such as "positive/negative cost contribution", "positive/negative value contribution", "refinement", "precedence" and "exclusion"; when users use the toolbar with drag-and-drop manner.
     * **1.2.2.1.2** The editor shall edit existing models, including adding the new attribute to the nodes and modifying node and link properties when users change the attributes from the dashboard of the node or link.
     * **1.2.2.1.3** The editor shall display the model with appropriate visual cues such as colors, shapes, and labels.
     * **1.2.2.1.4** The editor shall integrate with optimization tools such as OptiMathSAT to find an optimal solution to the models and display the results on the canvas.
     * **1.2.2.1.5** The editor shall find the maximum-value or minimum-cost solution according to the solutions criteria chosen by users.
     * **1.2.2.1.6** The editor shall save the current version of the user's model in the local storage of the browser for later use.
     * **1.2.2.1.7** The goal node and link types shall be clearly labeled and distinguishable in the toolbar.
     * **1.2.2.1.8** Nodes shall be resizable and have a minimum and maximum size.
     * **1.2.2.1.9** Nodes shall have a default color and shape.
     * **1.2.2.1.10** Nodes shall have a label that can be edited by users.
     * **1.2.2.1.11** Links shall have a tooltip that displays the link type and associated attribute value (e.g., cost, value).
     * **1.2.2.1.12** The editor shall add the attribute to the child node when the parent node has a new attribute.


* ### 1.2.2.2 Dashboard

     * **1.2.2.2.1** The dashboard shall set the attributes of the goal node or link when users have selected.
     * **1.2.2.2.2** The dashboard shall allow users to cancel or save their changes and close the dashboard.
     * **1.2.2.2.3** The dashboard shall have a consistent layout across all node and link types.


* ### 1.2.2.3 Canvas

     * **1.2.2.3.1** The canvas shall be resizable to accommodate larger or more complex goal models.
     * **1.2.2.3.2** The canvas shall support panning and zooming to allow users to navigate the model.
     * **1.2.2.3.3** The canvas shall provide visual feedback to users when nodes or links are being dragged or resized.
     * **1.2.2.3.4** The canvas shall support multiple selections of nodes and links and allow users to move or delete them in batches.
     * **1.2.2.3.5** For "positive value contribution", "negative value contribution", "positive cost contribution", and "negative cost contribution", the attribute value shall be displayed as a number in the middle of the arrow that represents the link.
     * **1.2.2.3.6** Collapsed nodes or groups shall be represented by a compact icon or symbol that indicates their type and status, such as a plus sign or a triangle.
     * **1.2.2.3.7** Collapsed nodes or groups shall retain their original position and connections in the diagram, and their icons or symbols shall be positioned appropriately.
     * **1.2.2.3.8** Collapsed nodes or groups shall be visually distinct from other nodes and links in the diagram, such as by using a different color or style.

* ### 1.2.2.4 Export

     * **1.2.2.4.1** The editor shall open a file dialog when users click an export option.

* ### 1.2.2.5 Finding Solution 

     * **1.2.2.5.1** The editor shall use an external optimization tool, which is OptiMathSat, to find an optimal solution to the goal model provided by users.
     * **1.2.2.5.2** The editor shall produce a solution if any exists after users click the "optimize" button.
     * **1.2.2.5.3** The editor shall point out the optimal solution in the goal model after the optimization process ends. Nodes that are part of the solution will be highlighted as green and other nodes will be highlighted as red.
     * **1.2.2.5.4** The editor shall provide users with error or success notifications after users click the "optimize" button.
     * **1.2.2.5.5** The editor shall allow users to customize the optimization criteria and constraints.

# 2. Non-Functional Requirements

## 2.1 Availability & Accessibility

* **2.1.1** The system shall work across different platforms and devices, including different versions of desktop browsers.
* **2.1.2** The system language shall be English.  
* **2.1.3** The system shall support [UTF-8](https://en.wikipedia.org/wiki/UTF-8) character encoding.  

## 2.2 Performance

* **2.2.1** The tool shall be capable of high performance and scalability, with the ability to handle large and complex diagrams with ease.

## 2.3 Compatibility

* **2.3.1** The system shall be able to import and export files in various formats such as JSON, SVG, PNG and SMT.
* **2.3.2** The system must be compatible with the latest versions of Google Chrome and Safari.

## 2.4 Maintainability

* **2.4.1** The system shall be designed with a modular approach, where each module can be developed and tested independently. This will allow for easier maintenance and updates in the future.
* **2.4.2** The project shall use a version control system, such as Git, to track changes to the code and allow for easy collaboration between developers.
* **2.4.3** The project shall have clear and comprehensive documentation that outlines the system architecture, design, and functionality.

## 2.5 Suitability

* **2.5.1** The system shall be designed to meet the functional requirements specified by the users.
* **2.5.2** The system shall be designed to provide a user-friendly and intuitive interface. 
* **2.5.3** The system shall provide reliable and accurate results, without data inconsistencies.