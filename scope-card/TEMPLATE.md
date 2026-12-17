# SCOPE card

Fill in one card per method and dataset, and attach it to your paper's supplement or to a pull request here. Each field follows Table 9 of the survey; the example entries come from that table.

**Method:**
**Paper (title, venue or arXiv ID):**
**Dataset and task:**

## S1 Class lists

Required: Base, novel, prompt names as files.
Example: DIOR 16/4, link in supplement.

Answer:

## S2 Setting

Required: ZSD, GZSD, OVD, training-free, OW.
Example: GZSD with HM.

Answer:

## C1 Pretraining corpora

Required: All corpora in backbone and detector.
Example: CLIP, RemoteCLIP corpus, LAE-1M.

Answer:

## C2 Test overlap

Required: Unseen / unlabelled / labelled per test set.
Example: DIOR: labelled in LAE-1M, use audited split.

Answer:

## C3 Tuning data

Required: Where thresholds were tuned.
Example: Held-out 10% of training split.

Answer:

## O1 Size strata

Required: AP or IoU for below 16, 16 to 32, above 32 px.
Example: Reported.

Answer:

## O2 Box type

Required: HBB, OBB or both.
Example: OBB.

Answer:

## P1 Templates

Required: Exact prompt strings.
Example: "a satellite image of a {}".

Answer:

## P2 Vocabulary

Required: Oracle and global results, ratio.
Example: 0.074 / 0.005, ratio 15.

Answer:

## E1 Cost

Required: Parameters, resolution, tiling, FPS, km2/s, GPU.
Example: 54M, 800 px, 34 FPS, RTX 4090.

Answer:
