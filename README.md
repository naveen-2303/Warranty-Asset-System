# Warranty and Asset System

This repository contains React screens and an Express API for product registration and maintenance tracking. See [Dashboard.js](Dashboard.js), [product routes](routes/productRoutes.js) and the [data models](models).

## Project layout

The React files and API share the repository root. The current package manifest declares the React toolchain. It does not include all server dependencies, and the React source is outside the usual src directory.

For the version with separate client and backend directories, see [Asset Guard Pro](https://github.com/naveen-2303/Asset-Guard-Pro-Final). Start there for local setup.

## Data hygiene

Use only synthetic records and local test documents. [The environment template](.env.example) describes the expected settings. Keep real values outside Git and never use credentials found in the repository history.
