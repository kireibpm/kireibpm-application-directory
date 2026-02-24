# KireiBPM Application Directory

This repository aggregates all the development artifacts of KireiBPM Application Directory

## Build 

Run `./mvnw clean verify` in a terminal. The result of the build is a BOS Archive in the `target` folder.

## Application content

* An application descriptor for KireiBPM Application Directory app (`applications/bonita-application-directory.xml`)
* The layout without menu as a development artifact
* The UI Designer pages development artifacts

## Customize the theme

In addition to development pages, you may also customize the default theme just by creating a new Theme in the Studio.
By default the built-in theme is used as starting point, so you just have to update the theme id in the application descriptor with your custom theme id.
