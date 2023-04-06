Below is an excerpt from a reference page created for a non-profit's IT team. The audience is technical. All identifiable information is redacted using a placeholder, and the application name is replaced with "ABC."

---

# [ABC] merge forms

**[ABC] merge forms**, **custom merge forms**, or **templates** are used in [ABC] to merge case information into a .docx or .pdf file. Clerks use merge forms to generate case-specific documents. All merge forms are assigned a letter code and title. Our users use two types of merge forms: state and local. State merge forms are approved by [committee name] and managed by [governing agency]. Local merge forms are supported and operated by [organization]'s IT.

## Functionality

[ABC] merge forms are Microsoft Word .doc files on state and local servers. Each merge form is designated a letter code. The letter code is used as the file name. The merge forms use Microsoft Word's [letter merge feature](https://support.microsoft.com/en-us/topic/how-to-use-the-mail-merge-feature-in-word-to-create-and-to-print-form-letters-that-use-the-data-from-an-excel-worksheet-d8709e29-c106-2348-7e38-13eecc338679) and references **MERGE.doc** at [file path] as the data source.

When a user enters the letter code into [ABC]'s document generation screen, CIT generates a temp **MERGE.doc** file at the data source location. [ABC] then opens the .doc file in Microsoft Word. Microsoft Word executes the letter merge function and uses **MERGE.doc** to populate case information. This generates a case-specific document (.docx file) for the user.

## Components

### File contents

[Screen capture of custom merge form with highlighted components]

1. [Governing agency] seal, [organization] name, and county located in the header
2. Text provided or approved by the original requestor
3. Letter merge fields mapped to [ABC] variables
4. Letter code, agency name, and revision date are located in the footer

### CIT requirements

1. Merge form file (.doc) placed in [_file path_] on CIT servers
2. Letter code created on [**screen code**]
3. Variables entered on [**screen code**]
4. Variables linked to letter merge fields on [**screen code**]

## Maintenance

### State merge forms

[Organization] IT does not support state merge forms.

A Helpdesk ticket is opened for state merge forms issues, then submitted to [governing agency]'s Helpdesk at [email address]. [Governing agency] will provide an incident number. The incident number and all following correspondences from [governing agency] are documented on the Helpdesk ticket.

### Local merge forms

A Helpdesk ticket is opened for local merge form issues and assigned to the designated Business Analyst.
> **NOTE**: The Business Analyst must collaborate with the user, Development team, Admins, or [governing agency] and assign sub-tasks to resolve local merge form issues.

The Business Analyst's tasks include:
* [Reviewing and creating new forms](link-to-how-to-guide)
* [Updating existing forms](link-to-how-to-guide)
* Resolving [[ABC] issues related to forms](link-to-tickets)
* Tracking [[governing agency] policies](link-to-policy-feed)

Local merge forms are located on the following servers:
* [Server name 1]
* [Server name 2]
* [Server name 3] ...

## Resources

### Links

* [Merge form samples](#)
* [Letter code list](#)
* [Merge form how-to guides](#)
* [CIT tutorials](#)

### Contacts

* [Governing agency] Helpdesk at [email address]
* [Governing agency representative] at [phone number] and [email address]