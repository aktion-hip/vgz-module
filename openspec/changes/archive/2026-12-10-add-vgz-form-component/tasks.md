# Tasks

## 1. Prerequisite check

- [x] 1.1 Confirm the deployed Forms module version is 2.5.3 or newer (2.7.12+ recommended for recipient-injection guards). Verify by reading the installed module version and confirming `info.magnolia.module.form.processors.SendConfirmationEMailProcessor` is available.

## 2. Component definition

- [x] 2.1 Create `templates/components/vgzForm.yaml` with `class: info.magnolia.module.form.templates.components.FormParagraph`, `modelClass: info.magnolia.module.form.templates.components.FormModel`, the shared `templates/form/form.ftl` script, `parameters.formEnctype: multipart/form-data`, and the `fieldsets` area referencing `form:components/formGroupFields`. Verify the YAML parses and the definition loads in Magnolia without errors.
- [x] 2.2 Add the `formProcessors` block: contact enabled, confirmation enabled, tracking registered with `loggerName: log-form` as in the Forms module definition. Verify all three processor names resolve to existing classes.

## 3. Authoring dialog

- [x] 3.1 Create `dialogs/components/vgzForm.yaml` as a legacy list-style dialog with tabs `tabMain`, `tabSubmit`, and `tabContactEmail`, mirroring the fields already offered by the decorated standard form (Title/Text/Form Name; Error Title/Success Title/Text/Track Mail; From/To/Subject/available fields/Type text-html). Verify the dialog opens with three tabs before adding the fourth.
- [x] 3.2 Add the `tabConfirmEmail` tab with From/To/Subject/available fields/Type text-html, a Send confirmation checkbox defaulting to off, and `confirmMailTo` defaulting to `${email}` while remaining editable. Verify the property names match the Forms module's `confirmMail*` contract.
- [x] 3.3 Add the component chooser label (following the existing `vgz-module.components.<name>.label` convention) to the German and English message bundles, and set the dialog's literal labels. Verify the picker shows the intended text.
- [x] 3.4 Document the component's authoring behavior in `README.md` (four tabs, confirmation opt-in, To expression example). Verify the documented steps match the dialog.
- [x] 3.5 Verify in Magnolia that the dialog shows four tabs in order, the checkbox is off by default, and the To field contains `${email}`.

## 4. Availability alongside the standard form

- [x] 4.1 Add `vgzForm` to the `left` and `rigth` areas of `templates/pages/vgz-page-text.yaml` while keeping `form`. Verify both entries are present.
- [x] 4.2 Add `vgzForm` to the `content` area of `templates/pages/vgz-page-textbild.yaml` while keeping `form`. Verify both entries are present.
- [x] 4.3 Add `vgzForm` to the `toggle` area of `templates/components/vgzToggleContainer.yaml` while keeping `form`. Verify both entries are present.
- [x] 4.4 Verify the page component picker offers both the standard form and `vgzForm` in all three page areas.

## 5. End-to-end verification

- [x] 5.1 On a test page, insert `vgzForm`, add an email field with a known control name, configure the administration tab, and submit with Send confirmation unchecked. Verify only the administration mail arrives.
- [x] 5.2 Enable Send confirmation with To `${email}` and submit. Verify both mails arrive; repeat once with Type text and once with Type html.
- [x] 5.3 Submit with an uploaded file and confirmation enabled. Verify the file is attached to both mails.
- [x] 5.4 Submit with confirmation enabled and an empty To. Verify the form shows the error state (and note whether the administration mail was already sent).
- [x] 5.5 Insert the standard `form` next to `vgzForm` and verify its dialog still has three tabs and its submission still sends only the administration mail.

## Workflow follow-up

- Archive the change after verification in a Magnolia instance satisfies the project's review requirements.
- Verify the archived specs reflect the shipped behavior.
