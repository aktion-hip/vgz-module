# Design

## Context

See `proposal.md` — Why. The relevant current state:

- The standard form comes from Magnolia's `form` module (2.7.x line, built for Magnolia 6.2.3) and is decorated by this light module: [form.ftl](../../../templates/form/form.ftl), [formEdit.ftl](../../../templates/form/formEdit.ftl), [formSubmit.ftl](../../../templates/form/formSubmit.ftl), and the field components `vgzFormField` / `vgzFormDate`.
- The module's `form` component already registers three processors: `SendContactEMailProcessor` (enabled), `SendConfirmationEMailProcessor`, and `TrackEmailProcessor`. The module's own fourth dialog tab (`tabConfirmEmail`) is hidden by [form.yaml](../../../decorations/form/dialogs/form.yaml), which overrides the tab list with three entries.
- The light module has no Java build; only existing module classes can be configured as processors.
- The Mail module's `FreemarkerEmail` renders `from`, `to`, `subject`, and body through Freemarker using the submitted form values, so the recipient can be an expression over control names.
- Magnolia 6.2 still resolves legacy-UI YAML dialogs through the compatibility module (`DialogTypeResolver` recognises the `form.tabs` shape).

## Goals / Non-Goals

**Goals:**

- Add `vgzForm` as a second, independent component that authors can insert wherever the standard form is available.
- Reuse the Forms module's processors, the shared form template, the field components, and the existing decorations.
- Keep the confirmation opt-in per form, with a configurable recipient expression.
- Keep the standard `form` component's authoring and runtime behavior identical.

**Non-Goals:**

- No custom Java module or custom FormProcessor.
- No best-effort confirmation semantics (a confirmation failure fails the submission).
- No support for the Forms module's `code` and `page` confirmation variants.
- No migration of existing content or changes to the existing form dialog.

## Decisions

### 1. Reuse the Forms module's confirmation processor

`SendConfirmationEMailProcessor` already reads `sendConfirmation`, `confirmMailFrom`, `confirmMailTo`, `confirmMailSubject`, `confirmContentType`, and the body from `confirmContentTypetext` / `confirmContentTypehtml`. `FreemarkerEmail` resolves From/To/Subject/body as Freemarker with the submitted form values.

**Alternative considered:** a custom processor in a Java module — rejected because it adds a build artifact and duplicates behavior that already exists; the light module cannot host Java anyway.

### 2. New component definition rather than extending the existing `form`

`templates/components/vgzForm.yaml` sets `class: info.magnolia.module.form.templates.components.FormParagraph` (required for processors to execute), `modelClass: FormModel`, `templateScript: /vgz-module/templates/form/form.ftl`, the `fieldsets` area referencing `form:components/formGroupFields`, and a `formProcessors` block that enables contact and confirmation and re-registers tracking as in the module.

**Alternative considered:** add the fourth tab to the existing `form` dialog — rejected because it would change every existing form's authoring UI, which the user explicitly did not want.

### 3. Mirror the E-Mail tab rather than re-enabling the native confirmation tab

The fourth tab uses the native property names (`confirmMail*`, `confirmContentType`) but mirrors the contact tab's field set and text/html switch, omitting the native `confirmMailType` and code/page options. This keeps the two tabs visually and structurally identical as requested, while staying compatible with the native processor.

**Alternative considered:** re-enable the module's `tabConfirmEmail` as-is — rejected because it has a different field set (`confirmMailType`, code/page switches) and does not satisfy "exactly the same fields".

### 4. Gate confirmation with the native checkbox, default off

The component definition enables `SendConfirmationEMailProcessor`; the tab's `sendConfirmation` checkbox (a `CheckboxFieldDefinition`, default `false`) is the per-form gate. The processor's own envelope already requires both conditions.

**Alternatives considered:** a hidden `sendConfirmation = true` — rejected because a form without a valid recipient would fail on every submission; marking To `required` — rejected because legacy dialogs validate required fields even when the checkbox is off, blocking saving.

### 5. Recipient is an editable Freemarker expression

`confirmMailTo` defaults to `${email}` and remains editable, so authors can reference whichever control name the form uses (for example `${kontakt_email}`). The informational `freemarkerParams` field already lists the form's control names in the same tab.

**Alternative considered:** hard-code a fixed control name — rejected because the user requires the control name to be configurable.

### 6. Legacy-UI YAML dialog

`dialogs/components/vgzForm.yaml` uses the legacy list-style dialog shape (`form.tabs[].fields[]` with `class:` field definitions), matching the Forms module's dialog and property storage. The CLI-generated new-UI `$type` scaffold is replaced.

**Alternative considered:** a new-UI dialog with `$type: switchableField` and `PrefixNameDecorator` — technically feasible in 6.2 but adds risk around subfield property naming (`confirmContentTypetext`), static form-field support, and visual inconsistency with the existing form dialog.

### 7. Literal English labels

Legacy dialog label i18n keys are derived from the dialog id and tab/field names, so referencing the module's label keys from a differently-identified dialog is brittle. The dialog therefore carries literal labels using the same wording as the existing form ("Form", "Submit settings", "E-Mail", "Confirmation E-Mail", "From", "To", "Subject", "Type", "Send confirmation").

**Alternative considered:** full i18n key bundles — deferred; literal labels can be replaced later without changing behavior.

### 8. Reuse the existing rendering path

`vgzForm` points at the existing `templates/form/form.ftl` and the existing `formGroupFields` area, so submission, validation, step navigation, error display, and all custom field types (`vgzFormField`, `vgzFormDate`) behave exactly as they do for the standard form. No new template or field component.

### 9. Offer `vgzForm` alongside `form` in the same areas

`vgzForm` is added to the `availableComponents` lists of `vgz-page-text` (left and right), `vgz-page-textbild` (content), and `vgzToggleContainer` (toggle). The `form` entries stay.

### 10. Give the two informational static fields distinct names

The E-Mail and Confirmation E-Mail tabs use `contactFreemarkerParams` and `confirmFreemarkerParams` rather than the module's shared `freemarkerParams` name. Legacy dialogs opened from the new UI are converted through `CompatibilityOpenDialogAction`; `DefinitionConverter.FORM` collapses duplicate field names across tabs, which left the first tab's informational field without a bound view. Distinct names keep both fields populated.

## Risks / Trade-offs

- **Admin mail already sent when confirmation fails** → Documented behavior (specs); confirmation defaults off; the available-fields list and default `${email}` reduce misconfiguration. A best-effort variant would require a Java module.
- **Empty or invalid To with the checkbox on fails the submission** → Default `${email}`, editable field, and the available-fields list; To cannot be conditionally required in the legacy UI.
- **Recipient injection through submitted values on Forms < 2.7.12** → Use an email-validated field for the recipient expression; 2.7.12+ adds `assertNoInjectedRecipients`. Verify the installed Forms version before rollout.
- **Forms version dependency (2.5.3+)** → Verify the installed module exposes `SendConfirmationEMailProcessor` and the `confirmMail*` properties; the processor name is checked by a manual smoke test.
- **Dialog copy drifts from future Forms module releases** (for example new security notes in 2.7.12) → Review the copied tab when the Forms module is upgraded.
- **Uploaded files are attached to both mails** → Native processor behavior; document it and avoid enabling confirmation on forms with large uploads if that is undesirable.
- **Tracking parity** → The module registers `TrackEmailProcessor` without enabling it; `vgzForm` copies that configuration so the `trackMail` checkbox behaves exactly as on the standard form.
- **Rollback removes a component that content may reference** → Removing the new files or availability entries leaves authored `vgzForm` content unrenderable; restore the files to roll back.

## Migration Plan

1. Deploy the two new files and the three availability edits as part of the light module.
2. No JCR migration is required; existing pages and the standard form are untouched.
3. Smoke-test in a Magnolia instance: insert `vgzForm`, confirm four tabs, configure both mail tabs, submit with the checkbox off (administration mail only), then on (both mails), including an email field and an upload.
4. Rollback: remove the `vgzForm` available-components entries first; remove the component and dialog files only if no authored content uses them, otherwise restore the files.
