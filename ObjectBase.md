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
`obj = obj.convert_to(Bplmodels::ImageFile)`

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


## simple_insert_file(file_path, file_name, ingest_source, institution_pid, original_file_location=nil, set_exemplary=nil)
If you have a single file with only a productionMaster datastream, you can call this method to create the files_hash for the main insert method for you.

## insert_new_file(files_hash, file_ingest_source, institution_pid, set_exemplary=nil)
The main method to insert a file that will become a new object. Passes a list of file_hashes. For an example of the hash, see  the BatchUploadsController process_excel method or the simple_insert_file method of ObjectBase.

## deleteAllFiles
Will delete all the files attached to this object.

## derivative_service(is_new)
Will call the service to create accessMaster and thumbnail files from your attached files on the object. The is_new flag indicates whether this is the first time the service is called to avoid regenerating the FITS information but isn't currently used. A sample call to this is:
`obj.derivative_service("true")`

## oai_thumbnail_service(is_new, urls, system_type, thumbnail_url=nil)
Different from the derivative service, this is used by OAI Objects to create thumbnails for the object. A sample usage might be:
`obj.oai_thumbnail_service("true", ["url/image1.jpg", "url/image2.jpg"], "general", "url/thumbnail.jpg")`

## cache_invalidate
Loris caches images that are used often and they are only cleaned up after weeks. So if you update an incorrect upload, the version one sees online may not change because the image is still in the cache. To fix this, one must call this that will call the AVI Processor to remove the cached image. Sample usage:
`obj.cache_invalidate`