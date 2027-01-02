# Backlog: ideas for net* libraries

Ideas, not plans: nothing here is decided or promised. This file is not part of the site (`_config.yml` excludes it), but the
repository is public, so don't name private repositories or customers here.

A good candidate is small, has few or no dependencies, is useful from a command line and in a playground, and works with the
libraries we have. Before starting one: check the alternatives on NuGet and whether the name is free.

## Consolidate what we already wrote

Code that exists more than once in our own repositories. The library replaces the copies.

| Idea | What it does | What it replaces | Alternatives seen on NuGet |
|---|---|---|---|
| **netid** (Net.Code.Identifiers) | Types for numbers with a published format: IBAN, BIC, enterprise number, GTIN and more. Always valid, and says why a text is not. See [below](#identifiers-barcodes-and-payments) | The number types in netqr, kbo, the `validator` app and private apps | Hubertech.Belgium, Finova |
| **netsafepaths** (Net.Code.SafePaths) | Safe file access for MCP servers, and for uploads and other paths from outside: one or more root folders with links followed and checked, read-only unless writing is allowed, size limits, and refusals that tell the agent what to do instead. With a test kit that tries the known ways out | The separate code for this in the tools of netcsv, netdiff, netgraph and netdocs | Owasp.Untrust.BoxedPath: one root, no read-only mode or size limit. McpProbe and others for testing |
| **netubl** | Read, write and check Peppol UBL invoices and credit notes, with errors that explain the fix | The reader in `apps`, a writer and a validator in a private app | International.EInvoicing, EInvoice.Countries.Belgium |
| **netschedule** | Belgian holidays, replacement days and working days. Also cron and calendar recurrence rules: explain them in words, list the next dates | The holiday and working day code in two private apps (the recurrence rules are new) | DateTimeExtensions (holidays), Ical.Net (recurrence) |
| **netsnap** | Approve the output of a test once, then review each change as a readable diff | The approved pages of netdocs, in a general form, with netdiff for the diff | Not checked |
| **netxlsx** | Read Excel sheets into an `IDataReader` or records, as netcsv does | The reader in netfin, and ExcelDataReader in two private apps | ExcelDataReader, very widely used |
| **netagent** (AgentBridge, name not decided) | Lets a page in the browser work with a coding agent on the same computer: connect once with a code, send messages both ways, wake an agent that waits, or start one (Claude Code, Codex, Copilot, OpenCode). A small server on the computer, and a client for Blazor | The generic connection code of a private app, kept apart from that app | Packages for the agent's side: LibAcp and AcpKit (the agent protocol), ClaudeCodeSdk and others. None seen that connects a web page |

## New

| Idea | What it does | Works with |
|---|---|---|
| **netquery** | Turn `amount>100 AND name:bakker` into a .NET filter or a parameterised SQL `WHERE`, with errors that point at the mistake | netdata, netcsv, netfin |
| **Find and mask** in Net.Code.Identifiers, instead of a library of its own (netredact) | Find the IBANs, national register numbers and card numbers in a text, with their type and place, and mask them before the text goes to a log or an AI model. Card numbers need a new type. It finds numbers, not names or addresses, so it never claims to make a text anonymous | netcsv, netmail |
| **netchart** | Turn rows into an SVG chart, the same output every time: columns, bars, lines. Only for PDF files and the command line; an app in the browser uses a well-known chart library | netcsv, netdata, netdocs |
| **netmail** | Open `.eml` and `.msg` files: the text, the tables and the attachments | netdocs, netubl, the `payqr` app |
| **netmark** | Turn messy HTML, such as mails and web pages, into compact Markdown | netmail, netdocs |
| **netdeps** | Show which repositories and projects depend on which packages, and what an upgrade affects | netgraph |

The alternatives for these are not checked yet.

## Identifiers, barcodes and payments

Net.Code.Qr (0.1.0-preview.1) is split into three packages, and then unlisted. Anything may break before 1.0.

### Net.Code.Identifiers

A value is always valid: no public constructor, and a failed parse gives the reason. English names, the official ones, with the
Dutch and French names in the documentation. A number that is known by its local name keeps it (`Bsn`, `Siren`).

| Namespace | Types |
|---|---|
| `Net.Code.Identifiers` | `Iban`, `Bic`, `CreditorReference`, `Isbn` |
| `Net.Code.Identifiers.Belgium` | `EnterpriseNumber`, `EstablishmentNumber`, `StructuredCommunication`, `NationalRegisterNumber` (BIS numbers too) |
| `Net.Code.Identifiers.Gs1` | `Gtin`, `Gln`, `Sscc`, `Gsrn` |

- The KBO open data of 14 November 2026 has no number with wrong check digits (3.7 million checked), so kbo can use these types.
- Validity never depends on the date of today.
- `NationalRegisterNumber.ToString()` masks the number, because it is personal data. The full number needs an explicit format.
- Equal means the same number: a `Gtin` with or without leading zeros, an `Isbn` of 10 or 13 digits. `Isbn` has a `ToGtin()`.

### Net.Code.Barcodes

Every code, QR included, without dependencies. A type is finished when an independent reader decodes it in the tests, the
examples of the standard match, and a page explains how it works.

1. QR, moved from Net.Code.Qr, with styling: colours, gradients and the text under a barcode, the same in SVG and PNG
2. Code 128, then Data Matrix
3. EAN-13, EAN-8, UPC-A, UPC-E and ITF; the GS1 forms of Code 128, Data Matrix and QR
4. PDF417 and Aztec
5. Micro QR, rMQR, Code 39, Code 93, Codabar and GS1 DataBar

Reading is out of scope for now, for every kind of code and for payments.

### Net.Code.EpcQr

SEPA payments as a QR code, on top of the other two, so that the rules of the standard are always applied. It has its own
repository and version, so it can be stable long before every barcode is done: netqr, renamed to netepc.

### Steps

Done on 2 January 2027: netid, netbarcodes (QR, Code 128 and Data Matrix) and netepc are released, and the apps and kbo use them.

All barcodes of the list above are on the default branch of netbarcodes, tested against a second library, and released in 0.1.0-preview.3. QR, Data Matrix, Code 128, EAN and UPC were also scanned in the playground.

Left before 1.0: scan the newer barcodes with a scanner that knows them, printed samples of all, and a payment code with a banking app.

## Suggested order

Done: **netid**, Net.Code.Barcodes and Net.Code.EpcQr.

1. **netsafepaths**: small, and the code exists four times. It is security code, so one fix should reach every tool. It needs a clear
   statement of what it doesn't protect against, such as a link swapped between the check and the read, and a way to report
   vulnerabilities.
2. **Find and mask** in Net.Code.Identifiers: small, and the rules for two of the three kinds of number are there.
3. **netquery**: small, and one way to filter for netcsv, netdata and netfin.
4. **netubl**: the most useful for business, if it offers more than the alternatives: it runs in the browser, and goes together
   with netdocs (the PDF with the UBL inside) and Net.Code.EpcQr (the payment code).

**netagent** waits for a second app that uses it, and for a security review: it opens a door from a web page to this computer.
**netchart** waits for a report that needs it.
Hold **netxlsx** until something needs more than ExcelDataReader gives.

## Source

The first list is from our own repositories. Most of the second, and the recurrence and snapshot ideas, were inspired by the
catalogue of [Meziantou.Framework](https://github.com/meziantou/Meziantou.Framework) (January 2027).
