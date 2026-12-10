# vgz-form Specification

## Purpose

Lets authors add a form that notifies the administration and, when enabled, also sends a confirmation e-mail to the address the submitter entered.

## Requirements

### Requirement: Extended form is available alongside the standard form

The system SHALL offer a `vgzForm` component in every page area that offers the standard form, and the standard form component SHALL remain available with unchanged behavior.

#### Scenario: Author inserts an extended form

- **WHEN** an author opens the component picker in a page area that offers the standard form
- **THEN** both the standard form and `vgzForm` are offered

#### Scenario: Existing standard-form pages keep working

- **WHEN** a page containing the standard form is rendered after this change is deployed
- **THEN** the standard form renders and submits exactly as before

### Requirement: Extended form offers four authoring tabs

The extended form SHALL present four authoring tabs: Form, Submit settings, E-Mail, and Confirmation E-Mail. The first three SHALL offer the same configuration as the standard form's corresponding tabs.

#### Scenario: Author opens the component dialog

- **WHEN** an author inserts or edits a `vgzForm` component
- **THEN** the dialog shows the four tabs in that order

### Requirement: Confirmation tab mirrors the administration e-mail fields

The Confirmation E-Mail tab SHALL provide From, To, Subject, Type (text or html), the mail body for the selected type, and an informational list of available form fields. It SHALL also provide a Send confirmation checkbox that is off by default.

#### Scenario: Author opens the Confirmation E-Mail tab

- **WHEN** the author selects the Confirmation E-Mail tab
- **THEN** the tab shows From, To, Subject, Type, the mail body, the available-fields list, and an unchecked Send confirmation checkbox

### Requirement: Confirmation sending is opt-in per form

The system SHALL send the administration e-mail on every valid submission. It SHALL send the submitter confirmation only when the form has Send confirmation enabled.

#### Scenario: Confirmation disabled

- **WHEN** a valid form is submitted while Send confirmation is unchecked
- **THEN** only the administration e-mail is sent

#### Scenario: Confirmation enabled

- **WHEN** a valid form is submitted while Send confirmation is checked
- **THEN** the administration e-mail and the submitter confirmation e-mail are sent

### Requirement: Confirmation recipient is configurable per form

The To field for the confirmation SHALL accept a Freemarker expression referring to a submitted form field by its control name. It SHALL default to `${email}` and SHALL remain editable.

#### Scenario: Recipient uses the default expression

- **WHEN** To is `${email}` and the submitted form contains a field with control name `email`
- **THEN** the confirmation is sent to the value the submitter entered in that field

#### Scenario: Recipient uses another control name

- **WHEN** To is an expression such as `${kontakt_email}` and the form contains a field with that control name
- **THEN** the confirmation is sent to the value the submitter entered in that field

### Requirement: Confirmation mail rendering follows the selected type

The confirmation SHALL be rendered with the selected content type, plain text or HTML, with Freemarker substitution for From, To, Subject, and body. Files uploaded with the form SHALL be attached, matching the administration e-mail.

#### Scenario: HTML confirmation with uploaded file

- **WHEN** Type is html and the submission includes an uploaded file
- **THEN** the confirmation is sent as an HTML message with submitted values substituted and the file attached

### Requirement: Confirmation failures fail the submission

A confirmation-processing failure, such as an empty or unresolved recipient or a mail transport error, SHALL fail the submission and show the form's error state. The administration e-mail MAY already have been sent when the failure occurs.

#### Scenario: Recipient expression is empty

- **WHEN** confirmation is enabled and the recipient expression resolves to an empty value
- **THEN** the submission ends in the error state instead of the success state

#### Scenario: Mail transport fails

- **WHEN** confirmation is enabled and the mail transport rejects the message
- **THEN** the submission ends in the error state
