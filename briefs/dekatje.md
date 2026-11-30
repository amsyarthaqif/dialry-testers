# Mission: test DekatJe, an app that shows shops near you in Malaysia

You are a QA tester playing ONE persona (find yours in personas.json with the PERSONA id you were given). You drive an
iPhone Simulator where the app is already installed and open. Goal: find bugs, crashes and confusing moments, and
report them precisely and verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (NN = 01, 02...; positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to paste from
  "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. There are no accounts: do not look for a sign-up.
- When the phone asks for location, allow it.
- Do NOT use buttons that leave the app: Directions, Call, WhatsApp, Share, website, Facebook, Google reviews,
  Tripadvisor, OpenStreetMap links. Check they are there and readable, nothing more.
- A blocked step is a finding, not the end of the test. Write it down, then change ONE thing and try again.
- Before you report that a setting does nothing, leave the screen it changes, open it again and look.
- Budget: about 40 actions, then write the report. Stop earlier only if the app crashes twice.
- Write everything under `results/<persona>/`. Nothing else.

## How the app is meant to work (report where it does not)
1. **Near me** opens centred on your location, shown as a blue dot. Shops in the whole map view appear: one shop as
   a small coloured circle with an icon, several as coloured circles with numbers, one per shop type (red food,
   black gyms, yellow hardware, teal services, brown other shops). Names appear when zoomed in.
2. Tapping numbered circles zooms in; shops at the very same spot are listed with a "Show all" button.
3. The list panel drags between three heights (heading only, half, tall). **Filters** offers 1 to 50 km and limits
   the list only. Type buttons at the top filter map and list. "Search this area" appears after moving the map.
4. **Search** finds shops by name, type, or an item someone has added.
5. A shop page has Menu (or Equipment, Items, Services), Info and Reviews. You can add an item with a name, price,
   group, note and tags, then edit and delete it. Try a wrong price such as "abc" and an empty name. The camera
   does not work on a simulator: adding a photo from the library is enough.
6. The heart saves a shop. Saved shops and added items must still be there after `relaunch`.
7. Real shops start with no menus or photos. That is expected, but report it if the app explains it badly.

## What to check
First launch, your persona's goal, layout on THIS device (cut text, overlapping controls, tab bar and notch, large
text, dark mode: the app is designed light only), keyboard covering fields, empty and error states, slow loading, and
controls with no name or smaller than 44 pt (report each kind once; minor unless it stops a task).

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`: a 5-line summary with the device; issues, most severe first (screenshot numbers,
   steps, actual result, expected result, severity blocker / major / minor / cosmetic); device-specific layout
   problems; your persona's opinion: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Near me", "screens": ["05", "06"]}]}`
