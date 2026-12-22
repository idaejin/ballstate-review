# Ball-state review

Review page (round 2, current): https://idaejin.github.io/ballstate-review/
Round 1 page (408 intervals, kept so that answers already saved there can be exported): https://idaejin.github.io/ballstate-review/v1/

After a team loses the ball, two different computer rules label the ball at each instant as **held**, **flight**, **loose** or **undetermined** from the point of view of the team that won it, using only event data. This page lets a human reviewer judge 648 sampled instants: the 408 of round 1 and 240 more drawn at random within strata fixed before any review. All are shuffled together, and the page does not show which stratum a card comes from.

For each instant the reviewer:

1. decides, from the listed events up to the instant, which state applies (H, F, L or U, with a reason for U). Neither rule's label is shown, before or after the answer;
2. optionally, with access to the match video, records what the ball was actually doing;
3. adds a note when the case is hard.

Answers stay in the reviewer's browser. The reviewer downloads them as a CSV and sends the file to the study team. Two reviewers should work independently, with different reviewer IDs. A reviewer who already did round 1 can tick "only cards not in round 1" and send both files.

`intervals.csv` lists the 648 instants and their events, without either rule's label. `v1/` holds the round-1 page, which reveals one rule's label after each answer and embeds those labels in its source; round-2 reviewers should not open it.

Event data: StatsBomb Open Data (https://github.com/statsbomb/open-data), used under its licence.
