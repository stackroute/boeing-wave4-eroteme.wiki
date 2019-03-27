
/*load child csv*/



LOAD CSV WITH HEADERS FROM "file:///ChildNodes.csv" AS row
MERGE (:children {id: row.ID, name: row.Name,  parent_id: row.parentID, type: row.Type,class:row.Class,relation: row.parentRelation,context: row.context})





/*load parent csv*/


LOAD CSV WITH HEADERS FROM "file:///ParentNodes.csv" AS row
MERGE (:parents {id: row.ID, name: row.Name,  parent_id: row.parentID, type: row.Type,class:row.Class,relation: row.parentRelation,context: row.context})





/*Relation of parent graph*/


MATCH (parent:parents)
MATCH (child:parents)
WHERE parent.id = child.parent_id
MERGE (child)-[:concept_of]->(parent)
	




/*Relation of child graph*/

MATCH (parent:children)
MATCH (child:children)
WHERE parent.id = child.parent_id
MERGE (child)-[:subconcept_of]->(parent)




/*Connect parent and child*/


MATCH (child:children)
MATCH (parent:parents)
WHERE parent.id = child.parent_id
MERGE (child)-[:subconcept_of]->(parent)
