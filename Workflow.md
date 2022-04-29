# Start
The basic workflow through the program is as follows:
1. In index.html, a gedcomx file can be uploaded. Its contents are saved in the local storage (dataLoader.js).
2. After submit, the user gets redirected to family-tree.html where the graph is drawn.

## Setup of graph controller
1. Graph controller loads gedcom data from local storage
2. Search field gets the person names
3. Id for starting point in the graph is fetched from url
4. graph model gets set up
5. With the resulting view graph, the graph view is drawn

## Setup of graph model
1. Find the start person by id
2. Add generations. The start person has gen 0, parents get childGen + 1 and children get parent generation - 1
3. Find all relationships the start person is in
4. Add all people in that relationship to the view graph
5. Add the relationship as a family node
6. Link the people to the family node
7. Add etc nodes for each yet invisible relationship, in which a visible person is

## Drawing the graph
Draw the appropriate shapes for persons, relationships and links.