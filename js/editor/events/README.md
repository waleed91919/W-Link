# Editor Events

## Overview
Manages modal form states, input event handlers, field synchronizations, and lifecycle mode transitions (new, edit, read-only, and frozen) for invoices (`Rechnung`) and offers (`Angebot`). It handles regulatory form constraints such as GoBD locking, B2C (PAngV) vs. B2B vs. B2G (EN 16931) customer typing, and § 13b UStG / § 48b EStG validation rules.

## Interface
- `handleAngebot13bChange()`: Syncs § 13b UStG tax exemption checkboxes between offer and invoice forms [`field-listeners.js:handleAngebot13bChange`].
- `handleAngebotMetaChange()`: Updates contracting metadata, customer types, and § 650m BGB warnings [`field-listeners.js:handleAngebotMetaChange`].
- `handleKundeSelect(event)`: Handles customer selection dropdown changes, populates contact details, and applies B2C/B2B/B2G rules [`field-listeners.js:handleKundeSelect`].
- `handleRechtlicheCheckboxes(triggeredById)`: Enforces legal compliance rules across tax and contract checkboxes [`field-listeners.js:handleRechtlicheCheckboxes`].
- `initRechnungDateHandlers()`: Attaches change listeners for invoice date, working days, and due dates [`field-listeners.js:initRechnungDateHandlers`].
- `addVerrechnung()`: Appends a prior invoice reduction entry to cumulative invoice settlement [`field-listeners.js:addVerrechnung`].
- `removeVerrechnung(id)`: Removes a prior invoice deduction by ID [`field-listeners.js:removeVerrechnung`].
- `validateRechnungLeitwegField()`: Validates the electronic invoice Leitweg-ID for B2G recipients [`field-listeners.js:validateRechnungLeitwegField`].
- `initRechnungLeitwegLiveCheck()`: Attaches live validation listeners to the Leitweg-ID input [`field-listeners.js:initRechnungLeitwegLiveCheck`].
- `applyRechnungReadOnlyMode(existing, form, submitBtn)`: Configures invoice modal for GoBD-locked view-only access [`form-modes.js:applyRechnungReadOnlyMode`].
- `fuegeDauerrechnungsChipHinzu(existing)`: Adds status chip badges for recurring plans and collective invoices [`form-modes.js:fuegeDauerrechnungsChipHinzu`].
- `applyRechnungEditMode(existing, form, submitBtn)`: Configures modal inputs and actions for editing existing unlocked invoices [`form-modes.js:applyRechnungEditMode`].
- `applyRechnungNewMode(form, submitBtn)`: Resets modal form controls to defaults for creating a new invoice [`form-modes.js:applyRechnungNewMode`].
- `applyManuelleNummernSetting(existing)`: Enables or locks manual document number editing based on settings [`form-modes.js:applyManuelleNummernSetting`].
- `setRechnungCustomerType(type, options)`: Toggles customer type between B2C, B2B, and B2G, enforcing tax and input rules [`form-modes.js:setRechnungCustomerType`].
- `setEingabeModus(mode, options)`: Switches price calculation mode between `netto` and `brutto` [`form-modes.js:setEingabeModus`].
- `updateAngebotModalFooter(angStatus, existing)`: Renders context-sensitive action buttons based on offer workflow status [`form-modes.js:updateAngebotModalFooter`].
- `applyAngebotEditMode(existing, form, submitBtn)`: Populates and locks/unlocks offer modal for editing or viewing [`form-modes.js:applyAngebotEditMode`].
- `applyAngebotNewMode()`: Initializes offer creation form with auto-generated offer number and due dates [`form-modes.js:applyAngebotNewMode`].
- `setupRechnungModalUI()`: Prepares DOM modal structure and status options for invoice creation [`modal-events.js:setupRechnungModalUI`].
- `setupAngebotModalUI()`: Prepares DOM modal structure and status options for offer creation [`modal-events.js:setupAngebotModalUI`].
- `openRechnungModal(rechnungId)`: Opens modal dialog for creating, editing, or viewing invoices [`modal-events.js:openRechnungModal`].
- `openAngebotModal(angebotId)`: Opens modal dialog for creating, editing, or viewing offers [`modal-events.js:openAngebotModal`].
- `closeRechnungModal()`: Hides the editor modal window [`modal-events.js:closeRechnungModal`].
- `toggleAbschlagsKumulationUI()`: Shows or hides deduction settlements based on invoice billing type [`modal-events.js:toggleAbschlagsKumulationUI`].

## Invariants
- `[form-modes.js:setRechnungCustomerType]`: B2C customer type strictly mandates gross (`brutto`) price entry (PAngV) and disables § 13b UStG reverse charge; B2G strictly mandates net (`netto`) pricing (EN 16931) and Leitweg-ID validation.
- `[form-modes.js:applyRechnungReadOnlyMode]`: Invoices locked under GoBD immutable archive rules must have all inputs disabled and submission controls hidden.
- `[form-modes.js:applyAngebotEditMode]`: Offers with status `VERSENDET`, `ANGENOMMEN`, `ABGELEHNT`, or with an active freeze snapshot freeze all form fields (`state.isEditorReadOnly = true`).
- `[field-listeners.js:validateRechnungLeitwegField]`: Leitweg-ID is mandatory for public authority customers (`B2G`) under standard BT-10 / BR-DE-15.

## Side Effects
- `[field-listeners.js:handleKundeSelect]`: Mutates global `state.currentRechnungVerrechnungen`, customer details DOM container, and subcontractor § 48b warning banners.
- `[form-modes.js:applyRechnungReadOnlyMode, applyRechnungEditMode, applyRechnungNewMode]`: Directly alters form field disabled properties, classes, and modal action button layouts.
- `[modal-events.js:openRechnungModal, openAngebotModal, closeRechnungModal]`: Toggles modal CSS visibility class `hidden`, resets form inputs, and updates `state.isAngebotMode` and `state.isEditorReadOnly`.

## Verification
- Run: `npm test`
