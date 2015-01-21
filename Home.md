# App-Org

App-Org is a framework to manage, document and test applications installed on an HPC system.

## Links

 - [*app-org* script usage](App Org script usage)
 - [*app-org* source](https://github.com/nesi/app-org)
 - [creating a template](Creating a template)
 - Example: [NeSI application repo](https://github.com/nesi/applications)
 - Example: [NeSI generated documentation page(s)](https://github.com/nesi/applications/wiki)

## Description

The heart of the system is a filesystem-tree that contains folders which represent applications. Within those folders are subfolders, where files and metadata related to this application are stored. This structure is used act as a central point of storage for everything application-related, and one can auto-generate user- (and possibly admin-) documentation, run test jobs, benchmarks and so on.

## Structure

The folder structure of the application repository is still being worked on, so please don't hesitate to suggest changes.

This is how the root levels looks like at the moment:

    <Application-name>
        |
        |--- doc         ( Documentation -- referencing example jobs in the 'jobs' subfolder )
        |
        |--- install     ( Installation bits and pieces )
        |
        |--- jobs        ( Example jobs )
        |
        |--- modules     ( Module files )
        |
        |--- other       ( Miscellaneous, uncategorized files )

### doc

Markdown-based, documents in this folder are used to render user-facing documentation. Information in the modules folder is parsed to determine which applications are installed in which location.

#### 'doc' - sub-structure

    doc
      |
      |--- app.properties
      |
      |--- files (optional, directory)
      |      |
      |      |--- files related to documentation, e.g. scalability graph
      |      |--- ...
      |
      |--- Description.md (Recommended)
      |
      |--- Usage.md (Optional)
      |
      |--- [other markdown file].md (Optional)
      ...
      ...

#### app.properties

This file is a key/value properties file to store metadata about the application in question. There are no required keys per se, but a few highly recommended ones, since those are used in the subsequent rendering of an application-specific documentation page:

 - **homepage**: the official homepage of this application
 - **short_description**: A short description of this application, used if no longer description is available, and for potential mouse-over labels
 - **tags**: comma-seperated list of free-style tags for this application (for example: free,top_app,commercial,physics), can be used to sort applications, or to generate field-specific overview pages
 - **licensing**: the license of this application
 - **versions**: optional, if not using the modules sub-folder. The value represents the versions that are installed. Since versions are managed as a dictionary (key=location, value=version) and the install location can't be specified in this way, the key for versions specified here is 'N/A'.

Other fields could be install path, responsible admin contact etc.

When using templating via the app-org script, the properties are accessible via the keyname. For example the homepage value would be stored in ${homepage}. *tags* and *versions* keys are special. For *versions*, the value is stored as a dictionary, where the key is the location and the value is a list of versions. For *tags*, the value is stored as a list instead of the comma-seperated string it is specified as.

#### Markdown files

As with property keys in the app.properties file, there can be arbirtraily named Markdown (*.md) files in the *doc* folder, but there are two standard ones which are recommended to create (and fill with content), depending on the template one uses to generate the application documentation page.

When templating via the app-org script, one can use the variable ${md_files} to test whether a markdown file exists. Here's a snippet of code that tests for the *Description.md* file, renders its content if it exists. If not, it tests for the *short_description* property (from the *app.properties* file). If that doesn't exists either, it renders an alternative text:

    ### $contains is a helper method that is inserted
    ### into the template context as a variable
    #if ($contains($md_files, 'Description.md'))
        #parse ( 'Description.md' )
    #elseif(${short_description})
        ${short_description}
    #else
        No description available.
    #end

The default template uses the following three markdown files, and renders their content if they exist:

##### Description.md

A markdown-formatted text file, describing the software and its relevant features.

##### Usage.md

A markdown-formatted text file, describing how to use the software. Potentially including code example-app-repo.

##### Scalability.md

A markdown-formatted text file, outlining how well this particular application scales, and how to achieve good performance.

##### *files* subdirectory

This folder contains supplementary files that can be referenced from a generated documentation page. For example, to display an image do something like this:

    #set( $RAW_URL = "https://raw.github.com/nesi/applications/master/${application.name}" )
    #set( $DOC_FILE = "${RAW_URL}/doc/files/" )
    [[${DOC_FILE}/filename.png]]

### install

### jobs

A folder that contains example, test and benchmark jobs using an application. The jobs should be as generic as possible, so they can run on different platforms. This might not be possible in every case though.

Every job is contained in its own folder, where the folder-name is the (unique) job-id. The folder structure is as follows:

    jobs
       |
       |--- <jobname>
       |        |
       |        |--- job.properties
       |        |--- <job_desc_alias>.sl
       |        |--- <job_desc_alias>.md (optional)
       |        |
       |        |--- files
       |               |
       |               |--- <input_file1>
       |               |--- <input_file2>
       |
       |--- <jobname>
       |        |
      ...      ...
      ...      ...

When using templates via the app-org script, jobs can be accessed using the ${jobs} variable which is a dictionary where the key is the job-id, and the value a job object (check out app_org.py source for more details).

#### job.properties

Similar to the *app.properties* file, this is a key/value properties file. It's content can be accessed via the $job.properties variable (which is a dictionary) in a template, for example:

    $job = $jobs[$job_id]
    $job_name = $job.properties["name"]

There are no required keys, in fact the whole *job.properties* file is optional. Which properties you specify depends on the template you use to generate your application document pages. The default template uses:

 - **name**: a pretty name. If not specified, this defaults to the job-id

#### <job_desc_alias>.sl

A job description that can be used to successfully submit this job. The default template renders the content of this file within the generated application documentation page.

At the moment only slurm (*.sl) job descriptions are supported, although that can be changed in the future if necessary.

#### Markdown files

Similar again to how the application documentation works, every job folder can have an arbitray number of arbitrarily named markdown files. Which are required or optional depends on the template that is being used to render the documentation.

To access the markdown file within a template (in order to parse), one can do so by using a path like: *${job_id}/${markdown_file_name}*.

Within the template, the properties dictionary of a job object can be used to test whether a named markdown file exists by testing for it's key:

    #if($job.properties["Description.md"])
       #set( $job_description_md = "${job_id}/Description.md")
       #parse(${job_description_md})
    #end

Alternatively, the markdown files can be accessed like so:

    $job = $jobs[$job_id]
    #if ($contains($job.md_files, 'Description.md'))
    ... do something ...

Those are the markdown files used in the default template:

##### Description.md

A description pertaining to this particular job. Maybe explaining the science behind it, the nature of the input files, or the setup of the job.

##### <job_desc_alias>.md (optional)

If a markdown (*.md) file with the same name as the job description exists, it will be rendered as a description it. Only important if there are multiple job descriptions in one job folder.

### modules

This folder contains all the modules that are available for an application. Usually every version of a package that is installed has got its own modulefile. Also, the same version of an application could have different module files, depending on which architecture it is executed on.

This is how it looks inside that folder:

    modules
         |
         |--- <site>
         |       |
         |       |--- <qualifier>
         |               |
         |               |--- <module_file>     ( name should be version of application )
         |
         |--- <site>
         |
         ...
         ...

Depending on your setup, the *site* and *qualifier* folders could always be the same. The way the parsing works at the moment, *site* is not actually necessary (although it might be good to use it anyway for orders sake). Only the parent folder of the module file is used, and the name of this folder is used as the key for when the app-org script renders the versions available.

So, depending on your setup you could use the queue name, or the name of the cluster, or the location of the cluster as a *qualifier*. The app-org script will render the versions like:

    * qualifier
      * version 1
      * version 2
    * qualifier
      * version 1
      * version 3
    ...
    ...

### other

All un-categorized files pertaining to this application that don't fit anywhere else. Not used at the moment except for keeping everything connected to an application in the same space.
