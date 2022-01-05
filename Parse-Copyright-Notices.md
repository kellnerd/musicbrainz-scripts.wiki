## Collection of unsupported copyright notice formats


The major problem is that the userscript has to reliably detect the end of the copyright holders name. For the easy cases that was just a comma or a full stop, but now we need a special handling for Inc, Ltd, LLP and all the others.

- [ ] This one didn't work as far as adding the licensed to, it only worked for (P) & (C):
℗ & © «2016 Maspeth Music BV, under exclusive license to Republic Records, a division of UMG Recordings, Inc. (Eddie O Ent.)»
@tigerman325

  -> only matches "license**d** to"

- [ ] Doesn't add licensed to, but did add (P) & (C):
© 2021 SSA Recording, LLP, under exclusive license to Republic Records, a division of UMG Recordings, Inc. ℗ 2021 SSA Recording, LLP, under exclusive license to Republic Records, a division of UMG Recordings, Inc.
@tigerman325

- [ ] Same:
℗ «2021 SSA Recording, LLP, under exclusive license to Republic Records, a division of UMG Recordings, Inc.»
@tigerman325

- [ ] I just noticed that on SSA Recording, LLP, on all the above, that only SSA Recording is going into the search field. The LLP is being chopped off.
@tigerman325

  -> a comma is interpreted as end of the name

- [ ] HD Tracks API: Worked for (P) & (C), but cut off "Inc. and only searched for "The Weeknd XO". Distributed by didn't search at all.
"pLine": "Distributed By Republic Records.; ℗ 2011 The Weeknd XO, Inc.",
"cLine": "© 2011 The Weeknd XO, Inc.",
@tigerman325

- [ ] HDTracks API distributor line doesn't work at all (not that I expected it too).
"distributor": "Universal Music Group
@tigerman325


  -> currently only expected to work for copyright notices, but I think it should be easy to support this once "distributed by" is actually supported

- [ ] Didn't work without any dates:
℗ & © «Rare»
@tigerman325

- [ ] All of "Magic Quid Limited under exclusive licence to BMG Rights Management (UK) Limited" went into search and credited as.
℗ & © «2019 Magic Quid Limited under exclusive licence to BMG Rights Management (UK) Limited»
@tigerman325

  -> only comma and full stop are interpreted as end of the name right now