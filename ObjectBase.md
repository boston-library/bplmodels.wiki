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

## convert_to(klass)
Expects the following args:
* klass is the class to convert the object to.

**Example:**
`obj = obj.convert_to(Bplmodels::ImageFile)
obj.save`

## assert_content_model
This overrides default behavior in ActiveFedora and adds in our class hierarchy to the cmodels.

## generate_thumbnail_url(config_hash=nil)
Will generate the ark preview url for the object based on the values in ark.yml. Alternatively, you can pass in a hash that overrides that default values from ark.yml. This override is often done in the AVI Processor for OAI objects.

## generate_uri 
Will generate the ark url to this object.

## to_solr(doc = {} )
The main logic the populates the solr.

## delete(delete_files=true)
Overrides the default hydra behavior. By default, will remove any associated files, but can pass a flag to delete the object but keep the files.