# Accessibility

> [!NOTE]
> Last Updated: <!-- AUTO:last_updated -->2027-01-01<!-- /AUTO:last_updated -->

## Commitment

The `ellaisys/aws-cognito` package aims to support accessible authentication experiences in Laravel applications. Authentication is a critical entry point: people should be able to understand the available actions, complete supported identity-verification steps, recover from errors, and use the interface with different input methods and assistive technologies.

Accessibility is a shared responsibility. The package can provide accessible defaults and reusable integration capabilities, while the consuming application remains responsible for the accessibility of its own routes, controllers, views, layouts, styling, content, and authentication workflows. Applications that customize or replace package views should preserve and, where appropriate, improve the accessibility of the resulting experience.

This document states the project's accessibility expectations. It is not a claim that every package version or consuming application conforms to a particular accessibility standard. No formal WCAG conformance claim is made by this document.

## Scope

Accessibility should be considered across the package's user-facing authentication experiences and integration guidance, including:

- Registration, sign-in, sign-out, and account recovery.
- Email or phone verification and password reset.
- Multi-factor authentication (MFA) and authentication challenges.
- Passkeys and WebAuthn/FIDO2 interactions.
- Remembered-device and device-authentication workflows.
- Validation, status messages, errors, and API responses that are presented to users.
- Documentation and examples that guide developers implementing these experiences.

The exact user interface and workflow available depend on the package version, the consuming application's integration choices, and the AWS Cognito configuration.

## Interface expectations

Where the package provides or documents user-facing interfaces, aim for the following:

### Keyboard access and focus

- All interactive controls should be operable using a keyboard without requiring a pointer.
- Focus should be visible and should follow a logical order through the interface.
- Dialogs and modal workflows should support appropriate focus entry, containment, dismissal, and return to the invoking control.
- Avoid keyboard traps and interactions that depend only on hover, dragging, or gestures.

### Structure, labels, and instructions

- Use semantic HTML elements for headings, forms, buttons, links, lists, and other interface structure.
- Give form controls programmatic labels; do not rely on placeholder text as the only label.
- Associate relevant instructions and validation feedback with their controls.
- Make required fields, input formats, and authentication-step expectations clear.
- Use descriptive link and button text that communicates the action.

### Errors and status feedback

- Identify errors in text and explain how the user can correct them when that information can safely be provided.
- Do not communicate an error, success state, or required action through colour alone.
- Make asynchronous status changes and authentication challenge transitions perceivable to assistive technology where applicable.
- Preserve entered information when it is safe and practical to do so, so users are not forced to repeat completed steps after an error.
- Avoid exposing whether an account exists or disclosing sensitive authentication details in error messages.

### Visual presentation

- Maintain sufficient contrast for text, controls, focus indicators, and meaningful graphical information.
- Support text resizing and browser zoom without loss of content or functionality.
- Avoid relying on colour, position, shape, or visual styling as the only way to convey meaning.
- Ensure responsive layouts remain usable at narrow viewport sizes and do not require unnecessary horizontal scrolling.

## Authentication-specific considerations

Authentication workflows introduce requirements that should be considered explicitly rather than treated as ordinary form submission.

### MFA and verification

- Clearly explain which verification step is required and what the user should do next.
- Label code-entry fields and communicate expected length or format.
- Do not rely exclusively on a visual countdown or colour change to communicate expiry.
- Provide clear feedback when a code is invalid or expired, without revealing sensitive account information.
- Where the configured Cognito workflow offers alternative supported verification methods, make those alternatives understandable and discoverable.

### Passkeys and WebAuthn/FIDO2

- Explain passkey actions in plain language, including when the browser or operating system will display its own authentication interface.
- Do not assume every user has a passkey, compatible authenticator, or device capable of completing a particular ceremony.
- Where the configured workflow supports another authentication method, make the fallback path discoverable.
- Handle cancellation, unsupported environments, and failed ceremonies with understandable feedback and a usable next step.
- Do not misrepresent browser or operating-system authenticator prompts as package-rendered UI; their presentation and accessibility also depend on the platform.

### Password and account recovery

- Label password fields and communicate applicable password requirements before submission where possible.
- Ensure show/hide password controls have an accessible name and expose their state.
- Make password reset and recovery steps understandable, including verification and completion states.
- Avoid clearing user input unnecessarily after validation or service errors.

## Developer implementation guidance

When integrating the package into a Laravel application:

1. Inspect the accessibility of the package-provided views and components in the exact package version being used.
2. Prefer the package defaults when they meet the application's requirements, but do not assume that a default view is accessible in every context or frontend stack.
3. When publishing, customizing, or replacing views, preserve semantic structure, labels, keyboard operation, focus behaviour, and perceivable feedback.
4. When implementing custom routes or controllers, ensure that validation and authentication outcomes can be presented accessibly by the consuming application's UI.
5. Keep authentication security intact. Do not weaken MFA, verification, rate limits, or other controls as an accessibility shortcut; instead, investigate supported alternatives and improve the explanation and interaction.
6. Test the complete workflow, including challenge transitions, errors, cancellation, and recovery—not only the initial login form.

Accessibility should be considered alongside security, privacy, and usability. A more accessible interface must not expose credentials, tokens, account existence, or other sensitive information.

## Testing and review

Accessibility checks should be included when changing user-facing authentication interfaces or workflows. As appropriate to the change, review:

- Keyboard-only operation and visible focus.
- Logical heading order, landmarks, form labels, and accessible names.
- Screen-reader announcements for validation errors, status changes, and modal interactions.
- Contrast, zoom, text resizing, and responsive behaviour.
- MFA, verification, password reset, and passkey flows, including failure and cancellation paths.
- Whether custom application views retain accessible behaviour after package defaults are replaced.

Automated accessibility tools can help identify some issues, but they do not replace keyboard testing, assistive-technology review, or testing the actual authentication workflow. Record the scope and results of any formal accessibility evaluation before making a conformance claim.

## Reporting accessibility issues

When reporting an accessibility issue, include, where possible:

- The affected package version and Laravel version.
- The affected workflow, route, component, or view.
- The input method or assistive technology involved.
- The steps needed to reproduce the issue.
- The observed behaviour and the expected accessible behaviour.
- Whether the issue occurs with package defaults or only after application customization.

Do not include passwords, access or refresh tokens, client secrets, verification codes, or other sensitive authentication data in an issue report.

## Ongoing improvement

Accessibility is an ongoing quality concern. The project should consider accessibility when introducing or changing authentication components, workflows, examples, and documentation. Where a limitation depends on AWS Cognito, a browser, an operating system, an authenticator, or a consuming application's custom UI, document that dependency clearly rather than implying that the package can control it.
