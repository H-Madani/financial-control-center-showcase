# Access control and privacy boundary

## Implemented controls observed

- Authenticated sessions protect application pages and APIs.
- Users have an `admin` or `user` role.
- Fine-grained permissions separate viewing from actions such as setting a priority, scheduling a payment, uploading a tax file, refreshing a ledger extract, running reconciliation, or managing users.
- Passwords are stored as salted digests in the reviewed implementation.
- Spreadsheet export sanitizes cells beginning with formula-like characters to reduce formula-injection risk.
- Production configuration expects secrets outside source control and keeps the database on a private application network.

## Showcase privacy review

This package contains only English explanatory text and synthetic SVG mockups. It intentionally excludes source files, executable content, real screenshots, production data, company or product names from the original environment, employee/customer details, internal addresses, configuration, tokens, passwords, and Git metadata.

## Not claimed

No penetration test, external security review, regulatory certification, single sign-on integration, or production audit result was found during the read-only review. These are therefore not presented as implemented capabilities.

