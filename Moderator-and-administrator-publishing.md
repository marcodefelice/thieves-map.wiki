# Moderator and administrator publishing

Thieves Map supports community reports, moderator reports, and official points added by an administrator. Public notes and map locations can identify people or homes, so keep descriptions factual and omit names, license plates, exact private addresses, and other identifying details.

## Community reports

Anyone can submit a report without an account. The form collects a location, event date and time, category, and optional notes. The server applies its anti-spam check when configured, a time limit, and a country check. Community reports are not independently verified.

## Moderator reports

A moderator can submit a report in the assigned area. The moderator confirms that they verified it, and their nickname is public.

In the map's report form, a direct report can be published without a source. If **Indirect report / news** is selected, a public HTTPS source is required. Reports created from the moderator portal's dedicated pin form require an HTTPS source.

Moderators can also verify or archive reports within their assigned area. These actions are recorded, and archived reports disappear from the public map.

## Administrator points

Administrators can publish a current informational point. Its source is optional, and its date must be within the past year. It appears as verified by “Punto Sicuro”.

An **official historical event** is kept in the map history. Its date must be within the past five years and cannot be in the future. The category must be theft, crime, or crime and disorder. A public HTTPS source is required, and the source host must be on the allowlist below.

## Sources for official historical events

The application currently accepts HTTPS URLs from:

- prefettura.interno.gov.it and its subdomains;
- interno.gov.it and its subdomains;
- carabinieri.it and its subdomains;
- poliziadistato.it and its subdomains;
- istat.it and its subdomains;
- municipal domains of the form comune dot name dot it (for example, comune.padova.it), with or without www.

A valid HTTPS article from a newspaper or another unlisted host is still rejected for an official historical event. The link was entered, but its host does not meet this publication type's official-source requirement. Use an accepted public-authority source, or select a publication type that matches the content and its date.

The allowlist is implemented in [lib/validation.mjs](https://github.com/marcodefelice/thieves-map/blob/main/lib/validation.mjs). Update this page whenever that list changes.

## Validation and errors

All source links must be valid public HTTPS URLs and must not contain embedded credentials. Source URLs can be at most 2,048 characters; public notes can be at most 500 characters. For the crime/suspicious-activity category, the submitter must confirm the selected place is public and does not identify a person or business. Administrator points must be in the configured admin country.

When creating an administrator point, validation errors appear beside the publish button so they remain visible on small screens.

## Related pages

- [[Using the map]]
- [[Responsible community reporting]]
- [Administrator publishing form](https://github.com/marcodefelice/thieves-map/blob/main/components/AdminModerators.js)