# Playwright Automation

Scripts for correcting incorrectly assigned breeding codes on eBird. Bird species and codes are configured in the script; review and edit them before running.

```sh
npm init playwright@latest
node ebird-fix-breeding-code.js
```

Copy `.env.example` to `.env` and fill in your credentials. Keep it private. The script modifies eBird records; confirm the intended species and breeding codes first.

[MIT License](LICENSE).
