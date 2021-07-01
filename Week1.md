# Week 1 Report (June 7 - June 14)

- Created wireframes of different colour scheme
- Had discussions on wireframe
- Finalized the wireframe
- Decided the libraries to be used
- Finalized the architecture of the codebase
- Created a pull request to add the folder structure in the main branch
- Added storage helper functions for cookies and local storage


## Proposed Folder Structure:

```
|-- public
|-- src
      |-- api // lists all the API functions
      |-- assets // contains all static assets like images
            |-- [+] images
            |-- [+] fonts
      |-- components // shared elements that can be used by all the pages
            |-- Header
            |-- Footer
            |-- [+]
            |-- Widgets
                  |-- [+] Buttons
                        |-- [+] tests
                        |-- index.js
      |-- constants // list of all the constants like endpoints
            |-- endpoints.js
      |-- pages // the actual pages to be displayed
      |-- services // defines all the API services
      |-- shared // shared helper components
      |-- styles // all the CSS styling files
      |-- App.js
      |-- Routes.js
      |-- index.js // entrypoint      
|-- package.json
```

## Pull requests

- [feat(structure): add folder structure](https://github.com/fossology/FOSSologyUI/pull/2)
