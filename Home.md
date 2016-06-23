Design Goals
============
Metadata is simply data that comes in small irregular chunks. Good metadata make both the creqtor's and the consumer's
life easier by regularizing data discovery without having to enforce or encode a complex file-naming convention.  Original file   names, provenance, and supercession can all be encoded into metadata. There are numerous challenges in dealing gracefully with metadata. Here are the ones that ``meta_iron``was designed to address:

1. Metadata needs *easy access*.  Consumers need to parse and write metadata regardless of 
   whether they are human or software, which computer language or editor they prefer,
  whether they are running in the browser or a standalone environment,
  whether served dynamically or are downloaded as static files.

2. Metadata is *hierarchical* in nature, and may be undefined at some
  levels and re-defined at others.  Consumers need to be able to
  access metadata from any part of a hierarchy without having to
  (download and) parse the higher levels.  This implies metadata needs
  to be *flattened* prior to consumption.

3. Metadata has *attributes* as well as values, e.g., units and definitions.
   These need to be propaged to the
   UI but not indexed.  For syntactical reasons they can't just be put
   into variable names, because units need special characters and
   definitions need sentences.

4. Consumers should be able to easily *add to or overwrite metadata* if
   they want so long as it resides in a private space.  This is the
   normal mode for data store developers who will later publish.

Here is the scheme meta_iron uses to address these goals:

* The data hierarchy is reflected in a directory hierarchy.  There
  are no OS-specific tricks such as symlinks or unions.  File names
  are kept as simple as possible.  

* There is only one filetype for metadata, and it is a tab-separated
  file with linux/MacOS linefeeds.  These files all have the extension
  ".tsv" and have keying and versioning info that make them safe for
  flattening.

* There is a required "root_metadata*.tsv" file that
  defines the dictionary of possible variable names and attributes.
  Any variable that is not in this map will throw an exception at meta_iron
  run time.  The following is the list of attribute definitions, each corresponding
  to a column:
..* type: one of the following strings: ['string', 'float', 'integer', 'string_list', 'integer_list',      'float_list'].  If not specified, the default is 'string'.  
..* label: a short printable label with caps, e.g. "Genome Size"
..* units: a units string, e.g. "Mbp" or "signatures/Gbp"
..* description: A long description suitable for tooltips.
..* index: A boolean, that if present and true, results in the value being indexed by the site indexer (e.g., by IRODS metadata or Lucene).

* Every directory with metadata requires a "node_metadata*.tsv" that defines 
  the directory type (e.g., transcriptome or assembly) as well as any directory-type-specific
  metadata (e.g., exact genome sizes).  There are two columns in this
  file, a variable name and a value.  

* meta_iron produces a flattened metadata file for every node in the
  tree called "metadata.tsv".  meta_iron produces this file by
  traversing nodes up the tree until it finds the root metadata
  file.  It then overloads descendants in order into a flat namespace
  doing type and bounds checking.

* meta_iron understands a variety of directory types and file types
  and will attempt populate metadata entries by programmatic means
  (i.e., by running ``gaemr`` on assembly files).

* meta_iron understands naming, keying, and versioning conventions
  and can handle file renaming.

* meta_iron understands curation preference and can deliver the
  preferred file in the latest version.
