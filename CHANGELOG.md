# CHANGELOG

All notable changes to PlotFlip will be documented here.

---

## [2.4.1] - 2026-04-29

- Patched an edge case in the title verification queue where plots with co-owner transfers were silently dropping the secondary titleholder from the compliance check (#1102). Nobody caught this for a while, oops.
- Fixed escrow release timing on Louisiana transfers — turns out their state filing office has a 10-business-day hold window that we weren't accounting for, funds were releasing too early (#1089)
- Minor copy fixes on the seller onboarding flow

---

## [2.4.0] - 2026-03-11

- Rolled out automated state filing support for Ohio, Georgia, and Washington. That brings us to 22 states with fully automated deed-of-conveyance submission (#998)
- Rewired the funeral home coordination module to use async job queues instead of the janky polling loop we had — assignment confirmations now propagate in near real-time instead of waiting up to 15 minutes (#1041)
- Added a "plot condition" disclosure field to listings after a few buyers complained they had no idea the grounds were in a flood-adjacent section. Sellers can now attach cemetery maintenance records and section maps (#1047)
- Performance improvements

---

## [2.3.2] - 2025-12-03

- Hotfix for a broken pre-need contract parser that was choking on older PDF formats from SCI-affiliated funeral homes (#892). This was causing a non-trivial number of listings to get stuck in the "pending verification" state indefinitely
- Bumped the escrow provider integration to their v3 API before they sunset v2 in January (#901)

---

## [2.2.0] - 2025-08-18

- Seller dashboard redesign. The old one was honestly embarrassing. New version shows title chain status, outstanding state filing steps, and estimated close timeline in one place without having to click around four different screens (#441)
- Added support for mausoleum crypt and columbarium niche listings — previously only in-ground plots were supported, which was leaving a lot of inventory off the table (#509)
- Implemented basic fraud flagging on new listings that cross-references plot parcel IDs against county assessor records to catch duplicate listings and already-transferred lots (#521)
- Fixed a timezone bug that was mangling transfer deadline calculations for sellers in Arizona (#888)