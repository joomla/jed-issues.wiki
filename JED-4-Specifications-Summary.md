This document outlines the required functionality needed for a Joomla component that will be incorporated into the new Joomla Extensions Directory (JED). The component should be a standard Joomla component, accompanied by modules and plugins. The search functionality will be provided by the existing Algolia extension. 

This is a technical document only, and outlines the who, why, what, and how of JED4. The design and concept of the new component will be discussed further once the logic is in place.

## Objectives

The main objective is to improve the current implementation of the JED component and its workflows. These include, but are not limited to:

* extension submissions
* listings and listing management 
* reviews and review management
* ticket submission and management
* reports and report management
* searching for an extension

## Extensions

Fields and forms are to match that of the current JED so that no functionality is lost. 

The main change from the current system is that a free and a paid version of the same extension will be submitted, managed and viewed on the same page. 

* When submitting a review, the user will need to select if they are reviewing the free or paid version. 
* Provide a ‘Request Merge’ option for extension developers to merge free and paid listings. Form to require a new description to be used the merged extension, instead of combining descriptions from the free and paid versions. 
* Reviews to be filterable by free / paid. 
* Overall score to be shown from both free and paid reviews, score also available for free and paid separately. 
* The JED checker and other automated tests will be run on upload to reduce publish times.
* The Update by XML URL will be queried once a day by the JED (and when a listings edit page has been saved). It will update certain editable fields for the listing. 

## Tickets

Tickets can be assigned to a specific sub-team: Listing, Reviews, Leadership etc. to reduce waiting times for replies.

A user can add a new reply to a ticket at any point throughout the tickets lifetime, except if its status is Closed. A new reply will change the status of the ticket accordingly.

## Reviews

Functionality to match current implementation. 

Scores to be entered on a 5-star scale, with half stars. There should also be an option to mark as ‘Not Applicable’ to give a NULL score (exempt from score calculations)

If Support has been marked as unavailable, then the support question should not be shown. 

The listings will receive a final score that will be calculated by an algorithm and based on a number of aspects. The result is displayed to the nearest half-star on the five-star scale.

## Users

### User Groups and Responsibilities

JED Users fit into one of the following groups. 

- JED Administrators: members of the Core JED team and have all permission rights in the system. 
- JED Listing Specialists: check listings when they are submitted or reported to ensure the listings comply with the ToS. They can also check and process tickets in permitted categories.
- JED Review Specialists: check reviews when they are reported and determine if those reviews comply with the ToS. They can also check and process tickets in permitted categories.
- JED Support Specialists: check and process tickets in permitted categories.
- JED Listing Owners: registered users that can submit extensions. They can unpublish their own listing and/or change or update the information in their listing. 
- JED Registered End Users (logged in): can add / edit their own extensions, leave reviews, report extensions / reviews, open tickets
- JED Public End Users (not logged in)

### Front-End User Area

To include all standard user and account functionality, such as forgot password, register, account details, etc.

Profile Page tabs:

- Tickets
- Reviews
- Account
- Favourites
- Extensions

## URL Structure and SEO Considerations

We need to ensure that the component meets the requirements of the SEO Team so that the new com_jed will perform better in search results. If other URLs are created, they must indicate the canonical URL for the content displayed.

- Extensions: /extensions/extension-name
- Categories: /categories/category-name
- Developer: /user/developer-name
 
## General Front-End Views and Functionality

### Homepage

From the top of the page down:

- Search
- Modules
- Category Tree display and navigation

### Search

- To be implemented using Algolia 
- To include all current features of existing search.
- Positioned at the top of every page

A search will result in a filtered list view. All list views will have the filters available on the screen. The whole website will be search-orientated.

### Modules

- Newly added extensions
- Top rated extensions
- Most popular extensions

### Additional Modules

On extension detail page: 

- Users also viewed
- Similar extensions
- Random choice

Homepage:

- Suggestions based on your view history and searches 

## Development Notes

- The codebase will be maintained on Github in a private repo owned by Joomla, accessible if the user has signed the JEDCA.
- Continuous Integration will be provided by Jenkins / Travis.
- All PRs will be submitted to the Development branch, which will get pushed to stage.extensions.joomla.org
- When fully tested, PRs will be merged to the Master branch, which will get pushed to extensions.joomla.org
- Local development will be achieved through the use of a Vagrant box.
- Whilst in development, PRs will get pushed to jed4.extensions.joomla.org
