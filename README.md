## About

I do security research as a hobby. Lately that's meant digging through self-hosted apps for access-control bugs.

## Published reports

| Project | Issue | Advisory |
| --- | --- | --- |
| Homeio | Accepted requests from other apps on the same server | [GHSA-783g-7xp8-q8qx](https://github.com/doctor-io/homeio/security/advisories/GHSA-783g-7xp8-q8qx) |
| Tianji | Read-only member can run workspace workers | [GHSA-8wxx-2m67-ggfv](https://github.com/msgbyte/tianji/security/advisories/GHSA-8wxx-2m67-ggfv) |
| Django Files | Cross-user private album details and sharing passwords exposed | [GHSA-mpp6-3c56-fwm8](https://github.com/django-files/django-files/security/advisories/GHSA-mpp6-3c56-fwm8) |
| Scrypted | Previous API token remains valid after password change until restart | [GHSA-3874-cq6j-939p](https://github.com/koush/scrypted/security/advisories/GHSA-3874-cq6j-939p) |
| Opengist | Cross-site request can unlink an OAuth login and lock out its user | [GHSA-r94p-cgwr-fq9w](https://github.com/thomiceli/opengist/security/advisories/GHSA-r94p-cgwr-fq9w) |
| HitKeep | Team administrators could change a team owner's role | [GHSA-xhhf-69gx-mh36](https://github.com/HitKeep/hitkeep/security/advisories/GHSA-xhhf-69gx-mh36) |
| Wizarr | Protect Wizard Access bypass through the Referer header | [GHSA-h8cr-rj4j-rpq6](https://github.com/wizarrrr/wizarr/security/advisories/GHSA-h8cr-rj4j-rpq6) |
| Remux | Authenticated users can change another account's avatar and display preferences | [GHSA-hm68-gmrm-vj3f](https://github.com/lostb1t/remux/security/advisories/GHSA-hm68-gmrm-vj3f) |
| Endurain | Public activity laps expose heart rate, power and cadence despite privacy flags | [GHSA-7cwv-fj44-27vx](https://github.com/endurain-project/endurain/security/advisories/GHSA-7cwv-fj44-27vx) |
| DBackup | Read-only API key can send a stored SSH password to a caller-chosen host | [GHSA-xfw2-4542-cvr6](https://github.com/Skyfay/DBackup/security/advisories/GHSA-xfw2-4542-cvr6) |
| R2 Manager Worker | Forged Origin header bypasses app authentication on unprotected Worker hostnames | [GHSA-p483-22hw-9vjv](https://github.com/neverinfamous/R2-Manager-Worker/security/advisories/GHSA-p483-22hw-9vjv) |
| wallabag | Tagging-rule import can lead to server code execution | [GHSA-2cfc-5mg3-74jc](https://github.com/wallabag/wallabag/security/advisories/GHSA-2cfc-5mg3-74jc) |
| MeTube | State-file overwrite can lead to command execution after restart | [GHSA-x5g3-pc4p-f56q](https://github.com/alexta69/metube/security/advisories/GHSA-x5g3-pc4p-f56q) |
| Authorizer | Organization-scoped SCIM token can deactivate a shared user across organizations | [GHSA-93q4-j2hq-5qgg](https://github.com/authorizerdev/authorizer/security/advisories/GHSA-93q4-j2hq-5qgg) |
| Mealie | Authenticated user can move a cookbook into another group and household | [GHSA-j54r-vc8f-xvx6](https://github.com/mealie-recipes/mealie/security/advisories/GHSA-j54r-vc8f-xvx6) |
| WriteFreely | Cross-user blog settings changes | [GHSA-7mmq-gh5f-97p3](https://github.com/writefreely/writefreely/security/advisories/GHSA-7mmq-gh5f-97p3) |
| SignetAI | Read-only team token can disable live session memory hooks | [GHSA-9rwp-jw4x-9r7x](https://github.com/Signet-AI/signetai/security/advisories/GHSA-9rwp-jw4x-9r7x) |
| ByteStash | Open registration can let a visitor claim the configured admin username | [GHSA-5929-vcmh-8xj5](https://github.com/jordan-dalby/ByteStash/security/advisories/GHSA-5929-vcmh-8xj5) |
| TutorLoom | Cross-organization task submission read and grading | [GHSA-p26p-j32r-wghj](https://github.com/pacewisdomhq/TutorLoom/security/advisories/GHSA-p26p-j32r-wghj) |
| HyCanvas | Private design's live updates exposed to an authenticated outsider | [GHSA-7h9c-g788-xh92](https://github.com/hyscaler/HyCanvas/security/advisories/GHSA-7h9c-g788-xh92) |
| WriteFreely | Cross-user post pin/unpin | [GHSA-hwfg-mg9c-cvgf](https://github.com/writefreely/writefreely/security/advisories/GHSA-hwfg-mg9c-cvgf) |
| OPNMGR | Read-only role could queue firewall service restart | [GHSA-r7xj-q84q-rpwc](https://github.com/agit8or1/OPNMGR/security/advisories/GHSA-r7xj-q84q-rpwc) |
| Deltos | Missing expense authorization on invite, move and attachment routes | [GHSA-57q8-w8c6-96xh](https://github.com/gnacho/deltos/security/advisories/GHSA-57q8-w8c6-96xh) |
| Plumio | Organization ban does not revoke API key access | [GHSA-rwq7-9wjw-5mw5](https://github.com/albertasaftei/plumio/security/advisories/GHSA-rwq7-9wjw-5mw5) |
| NetSendo | Forged Telegram callback can affect another user's Brain plan | [GHSA-2r7r-qw2c-222q](https://github.com/NetSendo/NetSendo/security/advisories/GHSA-2r7r-qw2c-222q) |
| NetSendo | Restricted API keys can read and change Brain settings | [GHSA-pw43-c4h2-3qm8](https://github.com/NetSendo/NetSendo/security/advisories/GHSA-pw43-c4h2-3qm8) |
| Shopnex | Unauthenticated embedded-app session token minting | [GHSA-47xq-vr2p-886g](https://github.com/shopnex-ai/shopnex/security/advisories/GHSA-47xq-vr2p-886g) |
| DomainMOD | Read-only users can delete and change data | [GHSA-rfj5-m543-5v38](https://github.com/domainmod/domainmod/security/advisories/GHSA-rfj5-m543-5v38) |
| Synaplan | Script execution through a widget SVG icon | [GHSA-qqg9-qv48-j8m8](https://github.com/metadist/synaplan/security/advisories/GHSA-qqg9-qv48-j8m8) |
| Synaplan | Private upload access through a public asset path | [GHSA-2x6x-8r52-pm58](https://github.com/metadist/synaplan/security/advisories/GHSA-2x6x-8r52-pm58) |
| CommaFeed | Cross-user category reference | [GHSA-g768-j372-vq35](https://github.com/Athou/commafeed/security/advisories/GHSA-g768-j372-vq35) |
| OpenBudgeteer | Logout does not revoke a copied authentication cookie | [GHSA-rrjg-wp5v-r32j](https://github.com/TheAxelander/OpenBudgeteer/security/advisories/GHSA-rrjg-wp5v-r32j) |
| clientst0r | Read-only members could change network configuration baselines and collection settings | [GHSA-m4vq-m69h-fr4x](https://github.com/agit8or1/clientst0r/security/advisories/GHSA-m4vq-m69h-fr4x) |
| Yamtrack | Calendar subscription token also authorizes unauthenticated media webhook writes | [GHSA-r4ff-5jvh-2fx4](https://github.com/FuzzyGrim/Yamtrack/security/advisories/GHSA-r4ff-5jvh-2fx4) |
