The app-org script contains functionality to manage an application repository structure, as well as createing summary and application specific documentation pages from templates.


# Install

    git clone https://github.com/nesi/app-org.git
    cd app-org
    pip install –editable .p

# Basic usage help:

    app-org --help

This page assumes you are using the default template to generate your documentation. If you want to create your own template, check out [link](TODO).

# Application repository

Everything this script does relies on the knowledge of where the application repository to use is. At the moment this always has to be specified via a commandline argument. The plan is to also support environment variables later on.

The parameter to specify is:

    app-org --app-repo [app-repo-path] [command] ....

# Documentation generation

## **create-doc**: documentation generation

    app-org create-doc --help

### Generate documentation for one application, output to stdout

Useful for developing your template, or to preview the output when you write application documentation.

    app-org --app-repo example-app-repo/ create-doc --template example-app-repo/app.md.vm --app R

### Generate documentation for all applications, output to directory

    app-org --app-repo example-app-repo/ create-doc --template example-app-repo/app.md.vm --output-dir /tmp/apps

## **create-summary**: summary page generation

    app-org create-summary --help

### Generate summary page, output to stdout

    app-org --app-repo example-app-repo create-summary --template example-app-repo/Home.md.vm

### Generate summary page, output to file

    app-org --app-repo example-app-repo/ create-summary --template example-app-repo/Home.md.vm --output-file /tmp/Home.md

## Generate summary and application documentation pages in one go

For this, all templates must be in the same directory, and they must have the extension *.md.vm* (alternatively, they can be specified in a comma-seperated string using the *--templates* parameter). The template to generate the application documentation pages needs to be specified by name seperately, or it must be named 'app.md.vm'.

All application documentation pages that are created will be put into a subfolder *apps* within the specified output directory.

The summary pages that will be created will be named the same as the template that is used to generate them, minus the *.vm* part of the file extension.

### Generate summary, using app.md.vm template for application generation

    app-org --app-repo example-app-repo/ create-all --template-dir example-app-repo --output-dir /tmp/apps
