# Proposal

## Why

Authors need a form variant that not only notifies the administration but also sends a confirmation to the submitter. Today the only form component offers a single contact e-mail: the Forms module's built-in confirmation mail capability is hidden by this light module's dialog decoration, so every form that needs a submitter confirmation would have to be configured outside the authoring UI.

## What Changes

- Add a new `vgzForm` form component, offered **alongside** the existing `form` component in the same page areas.
- Give `vgzForm` a four-tab authoring dialog: Form, Submit settings, E-Mail (administration, unchanged), and a new **Confirmation E-Mail** tab.
- The new tab mirrors the existing E-Mail tab field-for-field (From, To, Subject, Type text/html, body, available Freemarker fields) and adds a **Send confirmation** checkbox, off by default.
- The confirmation recipient is entered as a Freemarker expression referencing a submitted field (`${email}` by default, editable), so the author chooses the control name per form.
- Wire `vgzForm` to the Forms module's existing contact, confirmation, and tracking processors; the confirmation processor is enabled at the component level and gated per form by the checkbox.
- Reuse the existing form template, field components, and decorations. No Java, no new module, no custom processor.
- Leave the existing `form` component completely unchanged.

Out of scope: best-effort confirmation sending (native processors fail the submission together), the Forms module's `code`/`page` confirmation variants, and any change to the existing `form` component's dialog or behavior.

## Capabilities

### New Capabilities

- `vgz-form`: The authoring and runtime behavior of the extended form component, including its administration e-mail, its opt-in submitter confirmation e-mail, and dynamic recipient configuration.

### Modified Capabilities

- None.

## Impact

- **New files**: `templates/components/vgzForm.yaml`, `dialogs/components/vgzForm.yaml`.
- **Modified files**: `templates/pages/vgz-page-text.yaml`, `templates/pages/vgz-page-textbild.yaml`, `templates/components/vgzToggleContainer.yaml` (offer `vgzForm` in their component lists).
- **New labels**: component chooser label and legacy dialog labels.
- **Dependencies**: Forms module 2.5.3+ (`SendConfirmationEMailProcessor`, `confirmMail*` properties); 2.7.12+ recommended because it adds recipient-injection guards.
- **No changes** to the existing `form` component, its decoration, or the shared `templates/form/form.ftl`.
