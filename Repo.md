This repository is consolidated. Is that a good idea? Maybe...

# Structure

## Minimum basics

As a GitHub repository, there are some elements we need to include:

- readme.md
- LICENSE.md

ReadMe files have been around as long as I've been interacting with computers. These files create the landing page on GitHub and should at minimum describe the project.

The license is key. Many contributors and most businesses cannot many any use of the code in a repository without a license attached. There are many options within open source; and you can learn more at [the open source initiative](https://opensource.org/licenses).

For reference [this project is licensed](https://github.com/djfurman/well-managed-deployments/blob/develop/LICENSE.md)  under BSD 3-Clause.

## .github

GitHub allows for customization of project aspects and keep them from cluttering your repo by putting them into a dot-github directory.

- Issue Template
- Pull Request (PR) Template
- Contribution guide
- Issue/PR Template Combination

## Design

I picked up this directory from a colleague a few years back, it's a convenient place to put requirements documents and it's really nice on GitHub since PNGs and other artifacts are now "hosted" by a third party :sunglasses:

I use it to include:

- Draw.io diagram source (*.xml)
- Markdown notes on requirements
- Swagger documentation of interfaces

# Project Files

There seem to be two competing schools of thought on this. Each of the following could be their own repository or combined into these directories as described below and done in this project.

Several repositories certainly have advantages as PRs can be targeted to the repo to which it applies directly and lets maintenance teams split workload, but organizing them can be burdensome. GitHub organizations seem to be a good solution, but from personal experience it requires renaming for the forking pattern from which I've seen so much value.

## Infrastructure

Splits out provisioning and architecture related docs. In this project they are built as terraform files and designed to replicate an identical environment across prototyping, testing and production in one or more AWS accounts.

## SPA

An acronym for Single Page Application this is the root directory for the VueJS/Webpack project building the UI.

## Compute

The goal of the project is to fire the code contained in this directory in real-time as needed, allowing AWS to manage the servers, security, patching and deployment paradigms related to our code.

Note that there isn't a one-to-one relationship between serverless functions and directories within this structure. The grouping instead allows multiple entry points to automatically DRY up the codebase.
