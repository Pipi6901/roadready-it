# App Review follow-up: 4.3(a) and 2.5.4

Review: 7 December 2026, version 1.0 (11).
Submission: `59dc157a-ec68-4c61-a118-5c641da046af`.

## 2.5.4: unused background audio

RoadReady IT does not offer persistent background playback. The `expo-audio`
config plugin enabled it by default even though `app.json` did not explicitly
declare `UIBackgroundModes`. Background playback and recording are now disabled
explicitly. Background video and Picture in Picture are also disabled.
Foreground speech and video remain available.

Codemagic checks both the generated app Info.plist and the main app Info.plist
inside the exported IPA, failing before publishing if either declares `audio`.
It uses Node 22 because the Expo CLI requires Node >=20.19.4; the previous
20.11.1 configuration was below that requirement.

After merging, confirm that the Codemagic build and both checks pass. The
workflow uploads to App Store Connect; it does not submit to App Review.
The build number comes from Codemagic's increasing `BUILD_NUMBER` counter.
Select a new, processed build with a number greater than 11 for resubmission.
An OTA JavaScript update cannot change the rejected binary's Info.plist.

On a physical iPhone, check question speech and any available video, then
leave the app and lock the screen. Verify that the app remains usable on return
and does not provide persistent background audio.

## Repository validation (8 December 2026)

- TypeScript `tsc --noEmit`: passed.
- Expo config introspection using Node 22.23.5: `UIBackgroundModes` is empty.
  The original configuration generated `["audio"]`.
- The Python guard passed 19 CLI scenarios: original/current Expo-generated
  plist data, XML and binary plists, binary main-app plists inside synthetic
  IPAs, unrelated framework plists, malformed modes and files, missing or
  duplicate main-app plists, nonexistent files, unexpanded CI globs, multiple
  inputs, and no inputs. Synthetic IPAs are fixtures, not signed app builds.
- Codemagic YAML parses successfully; the generated-plist guard follows
  prebuild, and the exported-IPA guard follows archive/export, before publishing.
- ESLint completed with 14 errors in nine existing TypeScript/TSX files.
  Those files and the lint configuration are unchanged from master
  `e7b6d4f4d079a7300eb7eb217fff2344f52951ef`; this PR does not resolve them.

A native iOS build, a signed exported IPA, and physical-device checks still
need to be verified after merging. Storefront availability has not been changed.

## 4.3(a): overlapping storefronts (App Store Connect action required)

The reviewer explicitly asked for non-overlapping storefronts across similar
apps on the developer account. Repository changes do not change availability.
The reviewer did not name the other app, so check all related country variants.

In App Store Connect, open each related app and go to **Pricing and Availability
> App Availability > Manage > Manage Availability**. Clear the selected countries
("None" if shown), then select the intended countries explicitly. Check the
automatic availability in future countries setting as well.

One possible distribution is RoadReady IT only in Italy and RoadReady PL only
in Poland. Confirm the intended distribution before changing a published app.
If IT is Italy-only but PL remains worldwide, their storefronts still overlap.
Interface and translation languages do not restrict storefronts.

Record the actual country selections and attach screenshots to the review
reply. Restricting a published app removes it from sale in excluded storefronts;
existing customers can continue to receive updates. Do not claim availability
has changed until it has actually been saved and verified.

## Reply after both fixes are verified

Replace every bracketed field with verified facts before sending. This is a
draft, not a record of actions already completed in App Store Connect.

> Hello App Review Team,
>
> Regarding Guideline 4.3(a), we have updated storefront availability as follows:
> RoadReady IT: [countries]. [Other related app name]: [countries].
> We have verified that the selected storefronts of our related apps do not overlap.
> Screenshots of the updated availability settings are attached.
>
> Regarding Guideline 2.5.4, we have removed the unused audio background mode
> from UIBackgroundModes. We verified its absence in the exported IPA for
> version 1.0, build [new build number], which is selected for review.
>
> Thank you for reviewing these changes.

## References

- [Apple review guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Manage storefront availability](https://developer.apple.com/help/app-store-connect/manage-your-apps-availability/manage-availability-for-your-app-on-the-app-store/)
- [Expo audio configuration](https://docs.expo.dev/versions/v57.0.0/sdk/audio/)
