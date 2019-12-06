This document aims to provide an overview of the project's components and instructions relating to the project's maintenance and future development.

## Architecture

This project was developed as a static website with support for Progressive Web App (PWA) features. As a result, the website can be hosted without many special considerations or an advanced backend server. When hosting the project, a web server should be configured to serve the app's static content over https. The server should also be configured to return the site's `index.html` page when a requested static resource is not found (this can be achieved by setting `index.html` as the site's 404 page).

These hosting options have been configured for the project's current deployment at [snapp.wysiwyp.org](https://snapp.wysiwyp.org). This deployment is hosted using GitHub pages, which is a free and highly scalable hosting option. This hosting provider does not offer advanced backend features such as server-side scripting, although SNapp does not rely on these advanced features and hosting through GitHub pages offers additional benefits that make it a desirable option. For example, GitHub pages sites are hosted in the cloud and can scale up to meet high levels of demand. GitHub pages is also completely free, is very low maintenance, and is integrated into GitHub which the team is already using to manage the project's source code.

On GitHub, a `gh-pages` branch was created and populated with the app's static web content. The GitHub project was then configured to host the `gh-pages` branch using GitHub pages. The site's `index.html` file was copied to `404.html` within the branch so that the contents of the index page are served by GitHub pages when a requested page is not recognized. The client also purchased `wysiwyp.org` using Google Domains and registered a CNAME DNS record with Google to link the `snapp.wysiwyp.org` subdomain to GitHub pages at `wysiwyp.github.io`. The project's GitHub pages configuration options were updated to list `wysiwyp.github.io` as the project's custom domain name and to force the use of https when accessing the site's content. More detailed deployment instructions are included in the project's [README.md document](https://github.com/WYSIWYP/SNapp).

A diagram depicting the project's architecture is included below. This figure simply illustrates the client-server model used by the project. A client connects to the project's server at `snapp.wysiwyp.org` and downloads the app's static resources. The app then uses resource on the client's device to provide app functionality such as the ability to upload MusicXML documents for viewing and the ability to view recently opened files on subsequent visits the the app.

<img src="http://comp523k.web.unc.edu/files/2019/10/Architecture-Diagram.png" width="350"></img>





## Deployment

The project is currently deployed using [this site](https://pages.github.com/). The deployment can be updated by modifying the contents of this branch in GitHub. This is where the live app lives. The app is generally available. 
(the second link needs to be changed to the new site)

## Cost 

## Access
The client has admin access over the infrastructure. The project can be deployed by running rpm run build from the client directory. All code can be accessed form [GitHub directory](https://github.com/WYSIWYP/SNapp). 

## User stories
All the need-to-have user stories are complete. 
The nice to have user story we completed: 
As an advanced user, in order to add fingerings to a piece or fix issues with imported sheet music, I can access a page which lets me transpose the piece to another key or edit note properties.

## Highest Priority 
For the project: The project is ready to move on to getting user feedback from music players.
For the code: 