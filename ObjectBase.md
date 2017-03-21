# Methods

## mint(args)
Expects the following args:
* parent_pid => id of the parent object
* local_id => local ID of the object
* local_id_type => type of that local ID
* label => label of the collection
* institution_pid => instituional access of this file
* secondary_collection_pids => optional second collection the object belongs to

**Example:**
`Bplmodels::Book.mint(:parent_pid=>@collection.first.pid, :secondary_parent_pids=>secondary_collection_pids,:local_id=>@localid,:local_id_type=>@localid_type, :institution_pid=>@institution.pid)`