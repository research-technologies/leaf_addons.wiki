# EPrints JSON Importer

There is a WIP eprints json importer in this fork and branch of Hyku:

```
git clone http://github.com/ULCC/dart_hyku
git checkout kfpub

<setup the appliation as per the Hyku README> 
```

Run:

```bin/import_from_eprints_json <server> <json_file>```

For example:

```bin/import_from_eprints_json localhost path/to/my/file.json```

## What the script does

* Reads through the json and builds an object of a particular type
* Downloads the attached files and adds them to the object either as FileSets, or as Files within Filesets

## The Code

The importer code can be found here:

```
lib/importer/eprints
```


### Supported Models

This fork of Hyku has been enhanced with three new models:

* PublishedWork
* Book
* ConferenceItem

Currently the script will fail if the eprint['type'] does not match these.

Extend these by either adding a new model, or mapping the type to an existing model in the 'find_model' method of 
lib/importer/eprints/json_parser.rb

### Supported Fields

If a field isn't supported an error message will print on the screen as it runs.

To add support for a new field, add a method into lib/importer/eprints/json_mapper.rb

For example, to process an eprints field called 'lovely_field' and add it to a hyku property called 'lovely_field'.

```
    # Add lovely_field to attributes
    #
    # @param val [String] the value
    # @param attributes [Hash] hash of attributes to update
    # @return [Hash] attributes
    def lovely_field(val, attributes)
      attributes[:lovely_field] = [val]
      attributes
    end
```

**_Note:_**
* The property MUST be available to the specified model in Hyku
* This only works on fields at the top level of the eprints
* The method can be more complex, eg. see 'creator'
* Any fields that should not be processed at all should be added to the 'ignored' method in lib/importer/eprints/json_mapper.rb
* Any field that will be processed via a different method should be added to the 'special' method

### Files

During the initial processing of the json, two attributes relating to attached files are created:

* attributes[:remote_files] is processed during object creation and files are added to the object; files will be
downloaded from their remote urls and added to the object. This is for 'primary files', ie. those that are not the 
subject of a relation.
* attributes[:files_hash] is processed after object creation has completed and is used to update existing files with 
related files, for example 'extracted_text'

Currently only isIndexCodesVersionOf is supported. Thumbnails are ignored because Hyku will create new thumbnails, 
and no other relations have been added to the code.

**_Note:_**
* This assumes that files are web downloadable without restriction

### Special Behaviour

This script has been written for a specific eprints repository and the code contains some special rules for processing 
the data of that repository. These are marked KFSPECIFIC in the code.

In the long term, I plan to remove these specific behaviours into a fork and make the main body of the code more general
purpose.