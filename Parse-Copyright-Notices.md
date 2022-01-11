## Collection of unsupported copyright notice formats

_Entries for formats, which had caused issues previously, but are supported by now, have been ticked off in this list and added to the [test cases](https://github.com/kellnerd/musicbrainz-bookmarklets/blob/main/test/parseCopyright.test.js)._

The major problem is that the userscript has to reliably detect the end of the copyright holder's name. For the easy cases that was just a comma or a full stop, but we also need a special handling for company suffixes after a comma and/or dots which are part of the company suffix.

Version 2022.1.11 now detects "Inc." and "Ltd." (also without trailing dot), "LLC", "LLP", and " under " (for "X under exclusive license to Y") in addition to comma and full stop. Please let me know if you find more patterns which end the name of a copyright holder.

### Types

- **licensed to / licenced to / under exclusive license to / under exclusive licence to**
  - [x] This one didn't work as far as adding the licensed to, it only worked for (P) & (C):
    > ℗ & © «2016 Maspeth Music BV, under exclusive license to Republic Records, a division of UMG Recordings, Inc. (Eddie O Ent.)»
    - only matched "license**d** to"
  - [x] Doesn't add licensed to, but did add (P) & (C):
    > © 2021 SSA Recording, LLP, under exclusive license to Republic Records, a division of UMG Recordings, Inc.
    > ℗ 2021 SSA Recording, LLP, under exclusive license to Republic Records, a division of UMG Recordings, Inc.
  - [x] Same:
    > ℗ «2021 SSA Recording, LLP, under exclusive license to Republic Records, a division of UMG Recordings, Inc.»

- **distributed by** / distributor (unsupported)
  - [x] HD Tracks API: Worked for (P) & (C), but cut off "Inc. and only searched for "The Weeknd XO". Distributed by didn't search at all.
    > "pLine": "Distributed By Republic Records.; ℗ 2011 The Weeknd XO, Inc.",
    > "cLine": "© 2011 The Weeknd XO, Inc.",
  - [ ] HDTracks API distributor line doesn't work at all (not that I expected it too).
    > "distributor": "Universal Music Group
    - currently only expected to work for copyright notices, but I think it should be doable to support this now that "distributed by" is actually supported

### Company suffixes

- **LLP**
  - [x] I just noticed that on SSA Recording, LLP, that only SSA Recording is going into the search field. The LLP is being chopped off.
    - a comma was interpreted as end of the name

- **Inc / Inc.**
  - [x] HD Tracks API: Worked for (P) & (C), but cut off "Inc. and only searched for "The Weeknd XO". Distributed by didn't search at all.
    > "pLine": "Distributed By Republic Records.; ℗ 2011 The Weeknd XO, Inc.",
    > "cLine": "© 2011 The Weeknd XO, Inc.",

### Separators (terminate a copyright holder's name)

- [x] All of "Magic Quid Limited **under exclusive licence to** BMG Rights Management (UK) Limited" went into search and credited as.
  > ℗ & © «2019 Magic Quid Limited under exclusive licence to BMG Rights Management (UK) Limited»
  - only comma and full stop were interpreted as end of the name

### Other formats

- [x] Didn't work **without any dates**:
  > ℗ & © «Rare»

- [x] Phonographic copyright doesn't work if **preceded by release label**. On UMG releases this will be most of them. Did work on the copyright.
  > ℗Motown Records; 2021 UMG Recordings, Inc.
  >	© 2021 UMG Recordings, Inc.
  - Is there always a semicolon? It would be easy to skip the release label part in that case. _Done: Skip based on the presence of the semicolon._
  - Answer: Yeah. Most of the time I think there is a semicolon. I saw some of the working now, so looks like you fixed it.

- [x] Doesn't recognize **multi label splits** as separate releases. Shows as "Shady Records/Aftermath Records/Interscope Records" on search and credited as. Maybe "/" should be treated as a stop, but then there are a few labels where that's part of the name. In this case, it's 3 labels.
  > ℗ «2012 Shady Records/Aftermath Records/Interscope Records»
  - I could split names at slashes if that case is more common than label names which actually contain slashes. Do you have any other examples or perceived statistics?
    - Universal Music A/S 
  - Decided to split only if the resulting parts have at least two word characters to avoid splitting company suffixes like A/S, other cases should be rare and it's easier to cancel unwanted additional rel dialogs than to add those that were missed.

- [x] Found new common combination that doesn't work well right now for obvious reasons. It actually only searches "Warner Music Nashville LLC for the U" because of the period and then never even looks for WEA International Inc.
  > ℗ & © «2020 Warner Music Nashville LLC **for the U.S.** and WEA International Inc. **for the world outside the U.S.**»
