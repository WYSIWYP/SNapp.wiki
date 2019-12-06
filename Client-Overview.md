This document aims to provide an overview of the [SNapp project's](https://github.com/WYSIWYP/SNapp) components and instructions relating to the project's maintenance and future development.

## Architecture and Deployment

This project was developed as a static website with support for [Progressive Web App](https://developers.google.com/web/progressive-web-apps) (PWA) features. As a result, the app can be hosted without significant special considerations or advanced backend servers. When hosting the project, a web server should be configured to serve the app's static content over [https](https://help.github.com/en/github/working-with-github-pages/securing-your-github-pages-site-with-https). The server should also be configured to return the site's `index.html` page when a requested static resource is not found (this can be achieved by setting `index.html` as the site's [404 page](https://help.github.com/en/github/working-with-github-pages/creating-a-custom-404-page-for-your-github-pages-site)).

These hosting options have been configured for the project's current deployment at [snapp.wysiwyp.org](https://snapp.wysiwyp.org). This deployment is hosted using [GitHub Pages](https://pages.github.com/), which is a free and highly scalable hosting option. This hosting provider does not offer advanced backend features such as server-side scripting, although SNapp does not rely on these advanced features and hosting through GitHub Pages offers additional benefits that make it a desirable option. For example, GitHub Pages sites are hosted in the cloud and can scale up to accommodate high levels of demand. GitHub Pages is also completely free, is very low maintenance, and is integrated into GitHub, which is where the project's source code is maintained.

On GitHub, a `gh-pages` branch was created and populated with the app's static web content. Instructions for building the app so that it can be deployed are available in the project's [README.md file](https://github.com/WYSIWYP/SNapp). The GitHub project was then configured to host the `gh-pages` branch using GitHub Pages. The site's `index.html` file was copied to `404.html` within the branch so that the contents of the index page are served by GitHub Pages when a requested URL is not recognized. The client also purchased `wysiwyp.org` using [Google Domains](https://domains.google/) and registered a [CNAME](https://support.google.com/domains/answer/9211383?hl=en) DNS record with Google to link the `snapp.wysiwyp.org` subdomain to GitHub Pages at `wysiwyp.github.io`. The project's GitHub Pages configuration options were updated to list `wysiwyp.github.io` as the project's custom domain name and to force the use of https when accessing the site's content. More detailed deployment instructions are included in the project's [README.md document](https://github.com/WYSIWYP/SNapp).

A diagram depicting the project's architecture is included below. This figure simply illustrates the client-server model used by the project. A client connects to the project's server at `snapp.wysiwyp.org` and downloads the app's static resources. The app then uses resource on the client's device to provide app functionality such as the ability to open [MusicXML](https://www.musicxml.com/) documents for viewing and the ability to access recently opened files on subsequent visits to the app.

<img src="http://comp523k.web.unc.edu/files/2019/10/Architecture-Diagram.png" width="350"></img>

## Project Management

All project code is maintained online through the project's [GitHub page](https://github.com/WYSIWYP/SNapp). The client has been given ownership of the GitHub project. The project's deployment is also maintained through this GitHub repository. Project documentation can be found under the project's [README.md file](https://github.com/WYSIWYP/SNapp) and [GitHub wiki](https://github.com/WYSIWYP/SNapp/wiki). Comp 523 assignments completed for the project and other class related materials produced by the SNapp team are available on the group's [WEBDOTUNC WordPress site](http://comp523k.web.unc.edu/). UNC may delete this website in the future and, when this occurs, an archived version of the group website should be available at [web.archive.org/comp523k.web.unc.edu](https://web.archive.org/comp523k.web.unc.edu/).

The project codebase and deployment can be managed online through GitHub. All project code and materials are publicly available and are open source. Project code is currently released under the [MIT Licence](https://github.com/WYSIWYP/SNapp/blob/master/LICENSE.md) and all future developers are free to modify the code without restriction. GitHub currently does not charge for the ownership of a public repository and does not charge for GitHub Pages hosting. As a result, the project is currently free for the client and is not expected to incur charges unless GitHub changes their pricing model or the client moves the project to a different hosting provider.

## Progress Summary

The project's need-to-have user stories for this semester are copied below.

> - As a new or returning user, in order to view a MusicXML or SNapp file as WYSIWYP notation, I can upload the file from my local machine to have it converted and displayed within the app.
> - As a new or returning user, in order to share and print a MusicXML or SNapp file after it is converted to WYSIWYP notation, I can select an option within the app to generate the WYSIWYP output in a printable (PDF) format.
> - As a returning user, in order to access previously converted music files, I can open a page within the app that contains recent files with the most recently opened files listed first.
> - As a new or returning user, in order to adjust the preferences used to generate the WYSIWYP output, I can open a settings menu to adjust preferences including spacing, colors, notehead shapes, and other options.
> - As a new or returning user, in order to transfer my preferences between devices and store separate sets of preferences for different types of MusicXML files uploaded, I can export and import preference sets as SNapp settings files.
> - As a new or returning user, in order to access the app and my recently opened files, I can navigate to the SNapp webpage on my desktop or mobile device and do not need to log in.

All of the need-to-have user stories for this semester have been completed. Users can now access the app, upload MusicXML files, and view or download generated WYSIWYP output. Users can also access recently opened files, adjust WYSIWYP generation settings, and both export and import settings files. The app was also developed to be accessible on mobile and desktop devices without requiring that users log in.

The nice-to-have items outlined for the project at the beginning of the semester are listed below.

> - As a new or returning user, in order to quickly access recently opened files, I can search through the recent files list to find a song.
> - As a returning user, in order to identify a set of songs as my favorites, I can mark songs as favorites and can quickly access my favorited songs through a favorites page within the app.
> - As a new or returning user, in order to play songs more accurately, I can choose to listen to the song or activate a metronome with a cursor that progresses through the sheet music as I play.
> - As an advanced user, in order to add fingerings to a piece or fix issues with imported sheet music, I can access a page which lets me transpose the piece to another key or edit note properties.
> - As a new or returning user, in order to learn more about a piece of music that was converted, I can access a set of statistics collected from the currently opened piece.
> - As a new or returning user, in order to transition from using WYSIWYP notation to traditional notation, I can use a slider to replace the WYSIWYP elements with traditional elements through a series of intermediate hybrid notations.

While some progress was made this semester towards the completion of these nice-to-have elements, development efforts were generally focused on improving the capabilities of the WYSIWYP renderer rather than implementing these changes.

Some of these items, such as adding a search bar to the list of recent files and adding the ability to 'favorite' songs, would not be difficult to implement in the future and may improve the user experience. This semester, these smaller items were pushed to the bottom of the priority list in favor of adding more advanced WYSIWYP features such as rendering lyrics tracks, detecting and handling tied notes, supporting multiple staves and various instrument types, and accounting for edge cases in MusicXML such as pick-up notes and trills.

Some other nice-to-have items were considered out of scope for this semester, such as adding a mechanism to edit works and adding the ability to transition from WYSIWYP to traditional notation. Consideration was given to these long term objectives, however, and the WYSIWYP renderer was developed using technologies ([React virtual DOM](https://reactjs.org/docs/faq-internals.html) and [SVGs](https://www.w3schools.com/html/html5_svg.asp)) that are able to detect interactions with individual WYSIWYP elements and to render the elements necessary for WYSIWYP editing. Some configuration options were also added to support traditional notation features such as traditional clef symbols and the presence of sharp and flat notes. The work done this semester should serve as a solid foundation for the future implementation of these more advanced nice-to-have items.

## Next Steps

Moving forward, the client has expressed interest in evaluating the effectiveness of WYSIWYP notation when used to teach new music students to play instruments. The app developed this semester is able to generate works that can be used for this initial study.

The project codebase can be advanced by implementing additional features such as those outline as nice-to-have items in the [previous section](https://github.com/WYSIWYP/SNapp/wiki/Client-Overview#progress-summary). Additional development effort can also be spent to ensure that the WYSIWYP renderer reacts correctly to a wider range of edge cases and MusicXML features.