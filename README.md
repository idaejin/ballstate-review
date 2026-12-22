# Ball-state review: 408 intervals

Review page: https://idaejin.github.io/ballstate-review/

After a team loses the ball, an algorithm labels the ball at each instant as **held**, **flight** or **loose** from the point of view of the team that won it, using only event data. This page lets a human reviewer check 408 randomly sampled instants (two groups × three states × four time bands, 17 each, shuffled).

For each instant the reviewer:

1. decides, from the listed events alone, which state applies (the algorithm's label is hidden until the reviewer answers);
2. optionally, with access to the match video, records what the ball was actually doing;
3. adds a note when they disagree.

Answers stay in the reviewer's browser. The reviewer downloads them as a CSV and sends the file to the study team. Two reviewers should work independently, with different reviewer IDs.

`intervals.csv` lists the 408 instants and their events, without the algorithm's labels.

Event data: StatsBomb Open Data (https://github.com/statsbomb/open-data), used under its licence.
