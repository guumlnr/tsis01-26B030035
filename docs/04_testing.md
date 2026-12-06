# Testing, security and quality

## Automated checks
Checked HTML structure, required `data-section` and `data-testid` attributes, UTF-8 encoding, and absence of secrets or private fields.

## Manual user testing
Tested `KK`, `RU`, `EN`, and `JA` switching, Starter Pack tiles, subject cards, interactive pink vinyl disc, scroll cat, and `375px` mobile view on `https://gulnur26b030035.rf.gd/`.

## Defects and corrections
- Replaced external thumbnail URLs with inline SVGs before publishing to prevent broken images or third-party face/copyright issues.
- Set `group` in `submission.json` to `Tue, 16 - 19` and verified HTTPS access on `https://gulnur26b030035.rf.gd/`.

## HTTPS, input validation, secrets, authentication, failure handling, backup
Served over HTTPS (`https://gulnur26b030035.rf.gd/`); no login/authentication (`has_auth: false`), no unrequested user forms, no secrets committed, and full source backed up in GitHub (`tsis01-26B030035`, tag `v1.0`).
