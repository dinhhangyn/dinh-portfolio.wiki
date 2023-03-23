Below is an excerpt from a reference page created for a non-profit's IT team. The audience is technical.

---

# [Application] merge forms

**[Application] merge forms**, **custom merge forms**, or **templates** are used in [application] to merge case information to generate a .docx or .pdf document. Merge forms are used by [position title] to create case-specific documents. Our users use two types of merge forms: state and local. State merge forms are approved by [committee] and managed by [governing agency]. Local merge forms are approved and managed by [organization]'s IT.

## Functionality

[Application] merge forms are Microsoft Word .doc files on a sever location, which use Microsoft Word's [letter merge feature](https://support.microsoft.com/en-us/topic/how-to-use-the-mail-merge-feature-in-word-to-create-and-to-print-form-letters-that-use-the-data-from-an-excel-worksheet-d8709e29-c106-2348-7e38-13eecc338679) and data source at [file path].

When a user generates a document using a merge form, [application] generates a temp data file at the data source location, then opens the .doc file in Microsoft Word. Microsoft Word merges the information from the temp data file, which generates a case-specific document for the user.

## Components

### Content
[Screen capture of custom merge form with highlighted components] [Download link]

A. [Governing agency] seal, [organization] name, and county located in header
B. Text provided or approved by the original requestor
C. Letter merge fields mapped to [application] variables
D. Letter code, agency name, and revision date located in footer

###

## Maintenance

### State merge forms

We do not support state merge forms.

A Helpdesk ticket is opened for state merge forms issues, then submitted to [governing agency]'s Helpdesk at [email address]. [Governing agency] will provide an incident number. The incident number and all following correspondences from [governing agency] are documented on our Helpdesk ticket.

### Local merge forms

A Helpdesk ticket is opened for local merge form issues and assigned to the designated Business Analyst.
> **NOTE**: The Business Analyst are expected to collaborate with the user, Development team, Admins, or [governing agency] to resolve local merge form tickets.

The Business Analyst's tasks include:
* [Reviewing and creating new forms](link-to-how-to-guide)
* [Updating existing forms](link-to-how-to-guide)
* Resolving [application] [issues related to forms](link-to-tickets)
* Tracking [governing agency] [policies](link-to-policy-feed) affecting forms

Local merge forms are located on the following servers:
* [Server 1]
* [Server 2]
* [Server 3] ...

## Resources

### Links
* [Merge form how-to guides](#)
* [Merge form samples](#)
* [Letter code list](#)
* [Application tutorials](#)

### Contacts
* [Governing agency] Helpdesk at [email address]
* [Governing agency representative] at [phone number] and [email address]