# GitHub repository improvement inventory — 2026-12-15

This is an **initial coverage inventory**, not a security certification or a declaration that every repository is functional.

- Account: [Hayat-array](https://github.com/Hayat-array)
- Repository count at snapshot: **56**
- **12 private repositories** have now received a metadata/structure review. Changes were proposed in private PR branches only; live credentials were not shared or inserted into PR descriptions. Private code remains unmerged.\n- **Two tracked `.env.local` files** were found in `FoodRrestaurent` and `AI_linkedIn`; proposed PRs untrack them. Any exposed real credentials require manual provider-side rotation, and prior commits still retain historical values.
- Public projects with open review branches should have their checks, source diffs, preview builds and runtime behavior verified *before* merging.
- GitHub Actions syntax checks prove syntax; frontend CI builds prove a build in CI; neither proves end-to-end user experience.
- The Vercel production branch, Vercel environment variables, and running deployment settings were **not changed** by the creation of these PRs. An existing Vercel integration may automatically produce preview deployments for PR branches.
- Third-party forks/templates should retain license notices and author attribution.
- The ghfind score target is not guaranteed by adding CI or README files.

## Repository inventory

| Repository | Visibility | Status | Reference / next step |
|---|---|---|---|
| [gatsby-ecommerce-theme](https://github.com/Hayat-array/gatsby-ecommerce-theme) | public | Open PR #1 | https://github.com/Hayat-array/gatsby-ecommerce-theme/pull/1 |
| [content-ops-starter](https://github.com/Hayat-array/content-ops-starter) | public | Open PR #1 | https://github.com/Hayat-array/content-ops-starter/pull/1 |
| [HRANDER](https://github.com/Hayat-array/HRANDER) | public | Open PR #1 | https://github.com/Hayat-array/HRANDER/pull/1 |
| [Hayat-array](https://github.com/Hayat-array/Hayat-array) | public | Open PR #1 | https://github.com/Hayat-array/Hayat-array/pull/1 |
| [Portfolio](https://github.com/Hayat-array/Portfolio) | public | Open PR #1 | https://github.com/Hayat-array/Portfolio/pull/1 |
| [Sigma-Web-Dev-Course](https://github.com/Hayat-array/Sigma-Web-Dev-Course) | public | Open PR #1 | https://github.com/Hayat-array/Sigma-Web-Dev-Course/pull/1 |
| [Todo-List](https://github.com/Hayat-array/Todo-List) | public | Open PR #1 | https://github.com/Hayat-array/Todo-List/pull/1 |
| [Random_Story_Generate](https://github.com/Hayat-array/Random_Story_Generate) | public | Open PR #1 | https://github.com/Hayat-array/Random_Story_Generate/pull/1 |
| [Budget_Tracking](https://github.com/Hayat-array/Budget_Tracking) | public | Open PR #1 | https://github.com/Hayat-array/Budget_Tracking/pull/1 |
| [Pokemon-Card-Generator](https://github.com/Hayat-array/Pokemon-Card-Generator) | public | Open PR #1 | https://github.com/Hayat-array/Pokemon-Card-Generator/pull/1 |
| [Simple-Calculator](https://github.com/Hayat-array/Simple-Calculator) | public | Open PR #1 | https://github.com/Hayat-array/Simple-Calculator/pull/1 |
| [Movie_Recommendation](https://github.com/Hayat-array/Movie_Recommendation) | public | Empty repository | No application source to validate; no placeholder project invented. |
| [Ai_Assistant](https://github.com/Hayat-array/Ai_Assistant) | public | Open PR #1 | https://github.com/Hayat-array/Ai_Assistant/pull/1 |
| [Al_MUKAMMAL](https://github.com/Hayat-array/Al_MUKAMMAL) | private | Open PR #1 | https://github.com/Hayat-array/Al_MUKAMMAL/pull/1 |
| [LMS-Chatbot](https://github.com/Hayat-array/LMS-Chatbot) | public | Open PR #1 | https://github.com/Hayat-array/LMS-Chatbot/pull/1 |
| [Task-Application](https://github.com/Hayat-array/Task-Application) | public | Open PR #1 | https://github.com/Hayat-array/Task-Application/pull/1 |
| [Al_MUKAMMAL_PART_2](https://github.com/Hayat-array/Al_MUKAMMAL_PART_2) | public | Open PR #1 | https://github.com/Hayat-array/Al_MUKAMMAL_PART_2/pull/1 |
| [Bitlinks](https://github.com/Hayat-array/Bitlinks) | public | Open PR #1 | https://github.com/Hayat-array/Bitlinks/pull/1 |
| [ShopVibe](https://github.com/Hayat-array/ShopVibe) | public | Open PR #1 | https://github.com/Hayat-array/ShopVibe/pull/1 |
| [Code_With_H_Square](https://github.com/Hayat-array/Code_With_H_Square) | public | Open PR #1 | https://github.com/Hayat-array/Code_With_H_Square/pull/1 |
| [Bank_Management](https://github.com/Hayat-array/Bank_Management) | public | Open PR #1 | https://github.com/Hayat-array/Bank_Management/pull/1 |
| [Get-Me-A-Chai](https://github.com/Hayat-array/Get-Me-A-Chai) | public | Open PR #1 | https://github.com/Hayat-array/Get-Me-A-Chai/pull/1 |
| [Secret_Chat](https://github.com/Hayat-array/Secret_Chat) | public | Open PR #1 | https://github.com/Hayat-array/Secret_Chat/pull/1 |
| [Basic_Twitter](https://github.com/Hayat-array/Basic_Twitter) | public | Open PR #1 | https://github.com/Hayat-array/Basic_Twitter/pull/1 |
| [gesture-game-controller](https://github.com/Hayat-array/gesture-game-controller) | public | Open PR #1 | https://github.com/Hayat-array/gesture-game-controller/pull/1 |
| [FoodRush](https://github.com/Hayat-array/FoodRush) | public | Open PR #1 | https://github.com/Hayat-array/FoodRush/pull/1 |
| [FoodRrestaurent](https://github.com/Hayat-array/FoodRrestaurent) | private | Open PR #1 | https://github.com/Hayat-array/FoodRrestaurent/pull/1 |
| [qr_studio](https://github.com/Hayat-array/qr_studio) | public | Open PR #1 | https://github.com/Hayat-array/qr_studio/pull/1 |
| [DSA](https://github.com/Hayat-array/DSA) | public | Open PR #2 | https://github.com/Hayat-array/DSA/pull/2 |
| [Attendance](https://github.com/Hayat-array/Attendance) | public | Open PR #1 | https://github.com/Hayat-array/Attendance/pull/1 |
| [NeuroGuardAI](https://github.com/Hayat-array/NeuroGuardAI) | public | Open PR #18 | https://github.com/Hayat-array/NeuroGuardAI/pull/18 |
| [Kaun-Banega-Crore-Pati-game](https://github.com/Hayat-array/Kaun-Banega-Crore-Pati-game) | public | Open PR #1 | https://github.com/Hayat-array/Kaun-Banega-Crore-Pati-game/pull/1 |
| [visualizers-jump-game-ix-index.html](https://github.com/Hayat-array/visualizers-jump-game-ix-index.html) | public | Open PR #1 | https://github.com/Hayat-array/visualizers-jump-game-ix-index.html/pull/1 |
| [Minimum-Jumps-via-Prime-Teleportation](https://github.com/Hayat-array/Minimum-Jumps-via-Prime-Teleportation) | public | Open PR #1 | https://github.com/Hayat-array/Minimum-Jumps-via-Prime-Teleportation/pull/1 |
| [Cyclically-Rotating-a-Grid](https://github.com/Hayat-array/Cyclically-Rotating-a-Grid) | private | Open PR #1 | https://github.com/Hayat-array/Cyclically-Rotating-a-Grid/pull/1 |
| [Maximum-Number-of-Jumps-to-Reach-the-Last-Index](https://github.com/Hayat-array/Maximum-Number-of-Jumps-to-Reach-the-Last-Index) | private | Open PR #1 | https://github.com/Hayat-array/Maximum-Number-of-Jumps-to-Reach-the-Last-Index/pull/1 |
| [Add-Two-Numbers-Linked-List](https://github.com/Hayat-array/Add-Two-Numbers-Linked-List) | private | Open PR #1 | https://github.com/Hayat-array/Add-Two-Numbers-Linked-List/pull/1 |
| [Separate-the-Digits-in-an-Array](https://github.com/Hayat-array/Separate-the-Digits-in-an-Array) | private | Open PR #1 | https://github.com/Hayat-array/Separate-the-Digits-in-an-Array/pull/1 |
| [Pdf-Summarizer](https://github.com/Hayat-array/Pdf-Summarizer) | public | Open PR #1 | https://github.com/Hayat-array/Pdf-Summarizer/pull/1 |
| [Hayat_Ali_JECRC_Foundation_CEI](https://github.com/Hayat-array/Hayat_Ali_JECRC_Foundation_CEI) | public | Open PR #1 | https://github.com/Hayat-array/Hayat_Ali_JECRC_Foundation_CEI/pull/1 |
| [NEXUS.AI](https://github.com/Hayat-array/NEXUS.AI) | public | Open PR #1 | https://github.com/Hayat-array/NEXUS.AI/pull/1 |
| [epilepsy_detection](https://github.com/Hayat-array/epilepsy_detection) | private | Open PR #1 | https://github.com/Hayat-array/epilepsy_detection/pull/1 |
| [telegram_bot](https://github.com/Hayat-array/telegram_bot) | public | Open PR #1 | https://github.com/Hayat-array/telegram_bot/pull/1 |
| [Intelligent_Candidate_Discovery](https://github.com/Hayat-array/Intelligent_Candidate_Discovery) | public | Open PR #1 | https://github.com/Hayat-array/Intelligent_Candidate_Discovery/pull/1 |
| [DocMind](https://github.com/Hayat-array/DocMind) | public | Open PR #2 | https://github.com/Hayat-array/DocMind/pull/2 |
| [Claudex](https://github.com/Hayat-array/Claudex) | public | Open PR #1 | https://github.com/Hayat-array/Claudex/pull/1 |
| [DataPilot-AI](https://github.com/Hayat-array/DataPilot-AI) | public | Open PR #2 | https://github.com/Hayat-array/DataPilot-AI/pull/2 |
| [Telegram_Bot_Video](https://github.com/Hayat-array/Telegram_Bot_Video) | private | Open PR #1 | https://github.com/Hayat-array/Telegram_Bot_Video/pull/1 |
| [AI_linkedIn](https://github.com/Hayat-array/AI_linkedIn) | private | Open PR #1 | https://github.com/Hayat-array/AI_linkedIn/pull/1 |
| [almukammal](https://github.com/Hayat-array/almukammal) | public | Open PR #1 | https://github.com/Hayat-array/almukammal/pull/1 |
| [Reverse_Auction](https://github.com/Hayat-array/Reverse_Auction) | public | Open PR #1 | https://github.com/Hayat-array/Reverse_Auction/pull/1 |
| [RTXComputers](https://github.com/Hayat-array/RTXComputers) | private | Open PR #1 | https://github.com/Hayat-array/RTXComputers/pull/1 |
| [RR_PressureIQ_Dashboard](https://github.com/Hayat-array/RR_PressureIQ_Dashboard) | public | Open PR #1 | https://github.com/Hayat-array/RR_PressureIQ_Dashboard/pull/1 |
| [logo_remover](https://github.com/Hayat-array/logo_remover) | private | Open PR #1 | https://github.com/Hayat-array/logo_remover/pull/1 |
| [video2x-6.4.0](https://github.com/Hayat-array/video2x-6.4.0) | public | Open PR #1 | https://github.com/Hayat-array/video2x-6.4.0/pull/1 |
| [AeroLight-Studio](https://github.com/Hayat-array/AeroLight-Studio) | private | Open PR #1 | https://github.com/Hayat-array/AeroLight-Studio/pull/1 |

## Important follow-ups

1. Rotate/revoke any real credentials found in historical commits of `telegram_bot`, `Task-Application`, `Ai_Assistant`, `FoodRrestaurent` or `AI_linkedIn`. Removing strings from current files **does not** erase Git history.
2. `ShopVibe` is missing the manifest, entry point and TypeScript build configuration needed for a clean reinstall. Recover correct project artifacts rather than guessing dependency versions.
3. The Next.js application build jobs may require safe CI-only placeholders or build-time restructuring. Never put live production database credentials into public pull-request workflows.
4. `Portfolio` had a previously corrected CI-only missing MongoDB URI; its revised clean build passed. Live Vercel health must still be separately checked.
5. Review dependency advisories and the impact of merging each proposed fix into a Vercel-connected repository.
6. Prioritize meaningful tests and maintenance over artificial contribution counts or mass-generated commits.

## Recommended merge checklist

- Read the PR's diff and confirm the change is appropriate for the project.
- Confirm CI passed on its **latest head commit**, not an older run.
- For UI changes, manually run and inspect the application.
- For projects linked to Vercel, check preview build before merging to the production branch.
- Merge only when confident, then confirm the live site and roll back promptly if a regression occurs.

## Additional December 15 findings

- `FoodRrestaurent`: initial build failed because two routes imported a missing `@/lib/mongodb` module; PR uses existing `@/lib/db`. Latest build requires independent confirmation.
- `Al_MUKAMMAL`: tracked nested `app/.next` build outputs caused compilation failures; PR removes them only in the CI working tree before building and adds a nested ignore rule. Build outcome needs verification.
- `NeuroGuardAI`: a prior frontend `npm audit` failure reported a high-severity transitive `ws` advisory. A remediation note was proposed; dependency vulnerability **not yet fixed**.
- `video2x-6.4.0`: previous multi-platform build failures documented; upstream project provenance and complex toolchain need deeper review; **not fixed**.
- `Movie_Recommendation`: empty, so no working project or test suite can honestly be claimed. Do not insert an untested placeholder application simply for activity.
- `Telegram_Bot_Video`: README-only placeholder; a PR now clarifies that no executable bot implementation is committed.
- Never equate having an open PR with having a merged fix, a passing deployment or a higher third-party score.
