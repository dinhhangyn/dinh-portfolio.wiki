# [Application] merge forms

**[Application] merge forms** or **templates** are used in [application] to merge case information to generate a .docx or .pdf document. Merge forms are used by [position title]. Our users use two types of merge forms: state and local. State merge forms are approved by [committee] and managed by [governing agency]. Local merge forms are approved and managed by [organization]'s IT.

## Functionality

**[Application] merge forms are Microsoft Word .doc files on a sever location, which use Microsoft Word's [letter merge feature](https://support.microsoft.com/en-us/topic/how-to-use-the-mail-merge-feature-in-word-to-create-and-to-print-form-letters-that-use-the-data-from-an-excel-worksheet-d8709e29-c106-2348-7e38-13eecc338679) and data source at [file path].

When a user generates a document using a merge form, [application] generates a temp data file at the data source location, then opens the .doc file in Microsoft Word. Microsoft Word merges the information from the temp data file, which generates a case-specific document for the user.

## Components

* Text provided or approved by the original requestor
* Letter merge fields mapped to [application] variables
* Letter code, agency name, and revision date written in footer

## Maintenance

### State merge forms

We do not support state merge forms.

A Helpdesk ticket is opened for state merge forms issues, then submitted to [governing agency]'s Helpdesk at [email address]. [Governing agency] will provide an incident number. The incident number and all following correspondences from [governing agency] are documented on our Helpdesk ticket.

### Local merge forms

Local merge forms are supported by a designated Business Analyst. The Business Analyst's tasks include:
* Reviewing and creating new forms
* Updating existing forms
* Resolving [application] issues related to forms
* Tracking [governing agency] policies affecting forms