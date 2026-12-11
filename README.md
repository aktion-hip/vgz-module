# VGZ CMS

Magnolia light module for VGZ.

## Installation

```
mgnl jumpstart
cd light-modules
git clone https://github.com/aktion-hip/vgz-module.git
```

## Features

- Theme
- Pages
- Components: Text, People-Entry, Form (decorated Mangolia Form Module)
- App: VGZ-Events

## Usage

<!--
Provide details about how a developer can make the component template,
or other features provided by the light module, available to content
authors.

This can include any special instructions about webresources or
availability. This could include instructions on 3rd party dependencies
such as jquery.

Describe how a template can be configured with parameters if
applicable.
-->

### Form with confirmation e-mail (`vgzForm`)

`vgzForm` extends the standard form with a confirmation e-mail to the
submitter. It offers the same **Form** and **Submit settings** as the
standard form, an **E-Mail** tab for the administration notification, and
a **Confirmation E-Mail** tab.

To send a confirmation:

1. Insert a `vgzForm` component in an area that allows forms.
2. In **Confirmation E-Mail**, tick **Send confirmation**.
3. In **To**, enter a Freemarker expression that references the form
   field holding the submitter's address, for example `${email}`. The
   **Available fields for freemarker syntax** line lists the control
   names defined in the current form.
4. Choose **Type** (text or html), fill in the subject and mail body, and
   save.

Confirmation is off by default. When enabled, the submitter receives the
configured mail in addition to the administration notification; uploaded
files are attached to both mails.


## Information on Magnolia CMS

This directory is a Magnolia 'light module'.
https://docs.magnolia-cms.com


## License

GNU General Public License (see [LICENSE](./LICENSE))


## Contributors

Benno Luthiger
