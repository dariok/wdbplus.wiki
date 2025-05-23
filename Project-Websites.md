## General
*to be implemented and documented* 

With the implementation of `pages`, users can create project-websites directly in wdbplus, eliminating the need for external hosting and different technologies.

The **new collection structure** will look like this

pa000xxx               → Projekt-Collection in eXist
│     ├─ edition             → edited texts (can have sub-collections)
│     ├─ index               → index files
│     ├─ pages               → project website
│     │  ├─ texts            → TEI texts for website
│     │  ├─ project.xqm
│     │  └─ wdbmeta.xml
│     ├─ resources
│     │  ├─ blobs            → BLOBs 
│     │  ├─ css              → project specific css
│     │  ├─ html             → project specific Templating-HTML 
│     │  ├─ js               → project specific JavaScript
│     │  ├─ xq               → project specific Xquery
│     │  └─ xsl              → project specific XSLT
│     ├─ schema              → project specific Schema-files
│     ├─ project.xqm
│     └─ wdbmeta.xml

Within the subcollection `pages`, the same mechanisms that can be used to create a edition-project can be used to create a project-website. The website-texts have to be valid TEI. 

Inside {project-root}/resource a generic tei-pages.xsl will be created, inside pages.js and pages.css, users can modify and add functionality to the project website.