---
title: "Small JEPA: A 4M-Parameter World Model on Grid9"
excerpt: "I trained a four-layer CNN and an MLP, 4.0M parameters in all, as a world model on the six levels of Grid9. This is what it scores, how its size compares with the models Grid9 ships with, which settings move the number, and what I would not conclude from it."
date: 2026-12-07
topic: "Machine learning"
media: "[Chart: Grid9 planning success, mean of the six levels; Small JEPA at 74.4% beside CleanJepa's eight published rows and random moves]"
image: "/media/small-jepa-cover.png"
---

## A small exam, and a question

[Grid9](https://happyfox.dev/blog/the-first-exam-for-world-models/) is a benchmark for world models that is quick to train on. It comes with [CleanJepa](https://github.com/HappyFox001/CleanJepa), a small library of JEPA building blocks. There are six 9 × 9 grid worlds, drawn as 72 × 72 frames, and each level adds one thing a world model has to get right. A model is scored by planning: it gets a goal frame and has to reach it in the real environment.

| Level | What it tests, in the words of its authors |
|---|---|
| L0 empty | Plain movement on an empty board |
| L1 maze | Walls that force detours |
| L2 distractor | Ignoring motion the actions do not cause |
| L3 push | Pushing a block: sparse contact |
| L4 stochastic | Moves that slip half the time |
| L5 wind | A hidden wind the frame does not show |

CleanJepa publishes results for seven models on these levels. They are large networks for a 9 × 9 grid. Its recipe for [LeWM](https://arxiv.org/abs/2603.19312), for example, is a ViT encoder with a six-layer transformer predictor, 17.9M parameters, and it looks at three frames resized to 224 × 224.

That made me curious about the other end. How far does a plain, small network get on the same six levels, with the same kind of loss? I call that network **Small JEPA**. The code and every result file are in a [small repository](https://github.com/pratik-ingle/smallJEPA).

## The model

Small JEPA is a JEPA (a joint-embedding predictive architecture) with actions, and little else. An encoder turns a frame into a short vector z. A predictor takes z and the agent's move and has to produce the z of the next frame. Both frames go through the same encoder. There is no decoder that draws the frame back. There is also no second, slowly updated copy of the encoder (an EMA target) and no stop-gradient, the two usual guards against collapse.

- **Encoder:** four convolutions and an MLP. It reads one 72 × 72 frame as it is stored and writes it as 64 numbers.
- **Predictor:** an MLP with two hidden layers of 1,024 units. It takes the 64 numbers and the move, and gives the 64 numbers of the next frame.
- **Loss:** the mean squared error between the predicted and the encoded next z, plus 0.025 × [SIGReg](https://arxiv.org/abs/2511.08544). SIGReg pushes the latents of a batch towards an isotropic Gaussian, and it is the only thing here that keeps the encoder from giving every frame the same z. I wrote about it, and about collapse in general, in my [notes on world models](/writing/world-models/). This is the loss of LeWM, on a much smaller network.
- **Training:** 30 epochs with batches of 256, which takes about 50 seconds per level on one NVIDIA A30.

The whole model is under 60 lines of PyTorch. Here it is next to the LeWM that CleanJepa trains on Grid9:

[![Diagram: Small JEPA (one 72 × 72 frame, an encoder of four convolutions and an MLP with 2.8M parameters, a 64-number latent, an MLP predictor of 1.2M) beside LeWM in CleanJepa's Grid9 recipe (three 224 × 224 frames, a ViT encoder of 5.5M with a 0.8M projector, a 192-number latent, a transformer predictor of 10.8M with a 0.8M prediction head); below, the parameters of both on one scale, 4.0M against 17.9M](/media/small-jepa-architecture.png)](/media/small-jepa-architecture.png)

**Figure 1. Small JEPA beside LeWM as CleanJepa's Grid9 recipe builds it.** The number in each box is the parameters of that part. LeWM's parts are counted from CleanJepa's code at the commit used here; its training log prints the same total, 17.92M.

The two differ most in the predictor. LeWM's transformer predictor alone has 10.8M parameters, 2.7 times all of Small JEPA. Its encoder and projector have 6.3M, against 2.8M for Small JEPA's encoder. The two also see different things: one small frame here, three enlarged frames there.

## How small is small

[![Chart: parameters of each model in millions beside its Grid9 six-level mean. Small JEPA 4.0M and 74.4%; Token WM 17.2M and 47.7%; LeWM 17.9M and 49.3%; LpWM 17.9M and 46.3%; VICReg WM 17.9M and 43.3%; SADL 17.9M and 40.3%; INTACT 20.8M and 54.0% with CEM, 43.7% with its direct planner; DINO-WM 48.1M, of which 22.06M are a frozen pre-trained encoder, and 66.0%](/media/small-jepa-sizes.png)](/media/small-jepa-sizes.png)

**Figure 2. Parameters of each model (left) and its mean success over the six Grid9 levels (right), smallest model first.** The sizes of LeWM, VICReg WM, SADL, Token WM and INTACT are the ones CleanJepa's training logs print. LpWM has the same layers as LeWM. CleanJepa publishes no training log for DINO-WM, so I computed its size from its recipe: 26.05M trained parameters and a frozen, pre-trained DINOv2 ViT-S/14 encoder of 22.06M, 48.11M together. INTACT is one model scored with two planners: CEM, the sampling planner that every other row uses, and its own planner, which needs no search ("direct"). Success: Small JEPA is the mean of three seeds (whisker: one standard deviation each way); every other row is CleanJepa's published number, one seed.

Small JEPA has 4.0M parameters. The models CleanJepa trains from scratch have 17.2M to 20.8M, which is 4.3 to 5.2 times as many. DINO-WM has 12 times as many with its frozen encoder, and 6.5 times as many counting only what it trains.

I do not read a trend into the right-hand panel. The smallest model has the highest mean and the largest has the second highest, and the ones in between do not line up by size. What the figure does say is that 4M parameters are enough to do well on Grid9.

## Results

[![Grid9 planning success on each of the six levels: Small JEPA (mean of 3 seeds) beside CleanJepa's eight published rows and random moves](/media/small-jepa-grid9-levels.png)](/media/small-jepa-grid9-levels.png)

**Figure 3. Grid9 planning success by level.** Success in % of the 50 test tasks of each level, scored with CleanJepa's evaluation. Small JEPA: mean over three training seeds; the whisker is one standard deviation each way. Every other row: the number CleanJepa publishes as of 2026-12-06, one training seed each. The chart at the top of this post is the mean of the six levels.

[![Grid9 planning success by level as columns: Small JEPA (mean of 3 seeds, with whiskers) beside the eight rows CleanJepa publishes, and random moves](/media/small-jepa-grid9-columns.png)](/media/small-jepa-grid9-columns.png)

**Figure 4. The same results as columns, beside every model CleanJepa publishes.** One training seed each, as CleanJepa publishes them, and random moves. The two INTACT columns share a colour; the hatched one plans with its direct planner. Small JEPA: mean over three training seeds, with a whisker of one standard deviation each way.

Averaged over the six levels, Small JEPA plans **74.4 ± 3.1%** of the test tasks. That is the mean and the standard deviation over three training seeds, which score 77.0, 75.3 and 71.0. The six-level means of the published rows run from 40.3 (SADL) to 66.0 (DINO-WM).

Level by level it looks like this:

- **L1 maze and L3 push are its best levels against the others.** It is highest on both, with 84.7 and 94.7. L3 is where the gap is widest: the best published row there is INTACT with CEM, at 56.
- **L4 stochastic is a tie.** Small JEPA has 88.0 and the best published rows have 86, a difference of one task.
- **On L0 empty and L5 wind it is third.** DINO-WM (88) and Token WM (84) are ahead on L0, and INTACT with its direct planner (100, every task) and DINO-WM (80) on L5.
- **L2 distractor is its weak level.** It plans 32% of the tasks there. Random moves solve 16%, LeWM is one task ahead at 34%, and DINO-WM is far ahead at 62%.

Here is what that looks like, move by move:

[![Video: Small JEPA planning on the first 4 of the 50 test tasks of each of the six Grid9 levels, move by move; a green frame marks a task once its goal is reached](/media/small-jepa-video-overview.gif)](/media/small-jepa-video-overview.mp4)

**Figure 5. Small JEPA planning on each level.** The first 4 of the 50 test tasks of each level, in order, with the weights of training seed 1. Each panel is the 72 × 72 frame the model sees, with the goal cell outlined and a faint trail of where the agent (on L3, the block) has been; the frame turns green once the goal is reached. This is CleanJepa's evaluation replayed on the GPU the results were made on, and every task ends as it does in the result files. Videos of the first 8 tasks of each level: [L0](/media/small-jepa-video-l0.mp4), [L1](/media/small-jepa-video-l1.mp4), [L2](/media/small-jepa-video-l2.mp4), [L3](/media/small-jepa-video-l3.mp4), [L4](/media/small-jepa-video-l4.mp4), [L5](/media/small-jepa-video-l5.mp4).

## Which settings matter

The numbers above use 30 epochs, a predictor with 1,024 hidden units and a SIGReg weight of 0.025. I changed each of the three on its own, and the epochs and the weight together, with three seeds each, to see how much of the result hangs on them.

[![Chart: three panels, one per setting, with the mean success on each level for the default and for the other value. Epochs: 30 against 10 gives +3.9 points on the six-level mean and +24.0 on L3 push. SIGReg weight: 0.025 against 0.00791 gives −1.0 on the six-level mean. Predictor width: 1,024 against 512 units gives +3.3 and +15.3 on L3 push](/media/small-jepa-settings.png)](/media/small-jepa-settings.png)

**Figure 6. One setting changed at a time.** Filled dot: the default. Open dot: the other value. The number on the right is the default minus the other value, in points. Each dot is the mean of three seeds, and the runs in one panel were all made on the GPU named under its title.

### Epochs and the SIGReg weight

CleanJepa's recipes train for 10 epochs, so I ran Small JEPA for 10 as well. An epoch is not the same amount of training in the two codebases: 10 of mine are 2,070 updates with batches of 256, and 10 of CleanJepa's LeWM are 4,000 updates with batches of 128.

The SIGReg weight of 0.025 is a value I carried over from another task. The second value, 0.00791 (that is 0.025 / √10), comes from a weight search I ran in an earlier, private version of this code, which differed in a few details, a 512-unit predictor among them. The search tried 14 weights with one seed and scored them on validation tasks that leave the test tasks out. It is not in the repository. The runs at both weights are.

All four combinations were trained and evaluated on an RTX 4070 SUPER, with the 1,024-unit predictor. The results above were made on an A30, so the default setting appears twice in this post: 74.4 ± 3.1 there and 73.2 ± 0.8 here. When I compare two settings, both were run on the same card.

Success in %, mean ± standard deviation over three seeds; the best of each row is in bold and the second is underlined.

| Level | 10 epochs, weight 0.025 | 30 epochs, weight 0.025 | 10 epochs, weight 0.00791 | 30 epochs, weight 0.00791 |
|---|---|---|---|---|
| L0 empty | <u>80.0 ± 3.5</u> | 73.3 ± 6.1 | 77.3 ± 5.8 | **81.3 ± 4.2** |
| L1 maze | <u>89.3 ± 3.1</u> | **90.0 ± 4.0** | 80.0 ± 3.5 | 86.0 ± 3.5 |
| L2 distractor | <u>30.0 ± 5.3</u> | <u>30.0 ± 6.9</u> | 29.3 ± 6.1 | **31.3 ± 6.4** |
| L3 push | 64.7 ± 9.9 | <u>88.7 ± 1.2</u> | 60.0 ± 7.2 | **94.0 ± 2.0** |
| L4 stochastic | <u>83.3 ± 1.2</u> | **86.0 ± 5.3** | 82.0 ± 6.0 | 80.7 ± 5.0 |
| L5 wind | 68.7 ± 6.1 | 71.3 ± 4.2 | **75.3 ± 6.4** | <u>72.0 ± 2.0</u> |
| **Six-level mean** | 69.3 ± 3.2 | <u>73.2 ± 0.8</u> | 67.3 ± 1.5 | **74.2 ± 2.0** |

The same runs as columns, one figure for each weight, beside every model CleanJepa publishes:

[![Grid9 planning success by level with SIGReg weight 0.025: Small JEPA at 10 and 30 epochs beside the eight rows CleanJepa publishes, and random moves](/media/small-jepa-weight-0025.png)](/media/small-jepa-weight-0025.png)

**Figure 7. SIGReg weight 0.025, the default.** Small JEPA at 10 epochs (light blue) and 30 epochs (blue), mean over three training seeds with a whisker of one standard deviation, trained and evaluated on an RTX 4070 SUPER. The other columns are CleanJepa's published numbers, one seed each.

[![Grid9 planning success by level with SIGReg weight 0.00791: Small JEPA at 10 and 30 epochs beside the eight rows CleanJepa publishes, and random moves](/media/small-jepa-weight-00791.png)](/media/small-jepa-weight-00791.png)

**Figure 8. SIGReg weight 0.00791.** The same, with the smaller weight.

Training longer helps, and nearly all of the help is on one level. With the default weight, going from 10 to 30 epochs lifts the six-level mean from 69.3 to 73.2. L3 push goes from 64.7 to 88.7. The other five levels move by less than 7 points, and L0 goes down.

Between the two weights I see no winner. At 30 epochs the smaller weight is 1.0 point ahead on the six-level mean (74.2 against 73.2), which is three of the 300 test tasks. At 10 epochs it is 2.0 points behind. The levels trade places: at 30 epochs the smaller weight is ahead on L0 and L3, and the default is ahead on L1 and L4.

### Predictor width

These two were trained and evaluated on an NVIDIA A30, for 30 epochs with the default weight. The 1,024 column is the result shown in Figure 3.

| Level | 512 units | 1,024 units |
|---|---|---|
| L0 empty | 73.3 ± 2.3 | **74.0 ± 10.0** |
| L1 maze | **86.7 ± 3.1** | 84.7 ± 6.1 |
| L2 distractor | 25.3 ± 7.0 | **32.0 ± 2.0** |
| L3 push | 79.3 ± 2.3 | **94.7 ± 3.1** |
| L4 stochastic | 85.3 ± 4.2 | **88.0 ± 2.0** |
| L5 wind | **76.7 ± 6.1** | 73.3 ± 1.2 |
| **Six-level mean** | 71.1 ± 0.7 | **74.4 ± 3.1** |

With 512 hidden units the model has 3.15M parameters and a six-level mean of 71.1, 3.3 points below 1,024. Again most of the gap is L3 push (79.3 against 94.7), with L2 distractor next (25.3 against 32.0). The narrower predictor is ahead on L1 and L5.

The width is the one setting I chose with the test tasks in view. I had tried four predictors on them before fixing this one, and I kept the one with the highest six-level mean. The epochs and the weight were fixed before any Grid9 run. Later I also saw both weights on the test tasks in the private version, and I left the weight where it was.

### What I take from this

Pushing the block is the level that reacts to the training length and to the predictor's width. It gains 24 points from the first and 15 from the second, and no other level moves by as much as 7 points in those two comparisons. The weight moves no level by more than 8 points at 30 epochs.

The six-level mean stays between 67.3 and 74.4 across the six sets of runs, and every one of those means is above the 66.0 of the best published row. The closest is 10 epochs with the smaller weight, at 67.3 ± 1.5, where one of the three seeds (65.7) is below 66.0.

## What I would not conclude

A small, plain network, trained for under a minute per level on an A30, reaches these success rates on Grid9. That is all the results show. They do not show that small networks are better in general, and the comparison with the published rows is not a controlled one:

- **Three seeds against one, and 50 tasks per level.** The published rows are one training seed each, and one task is worth 2 points on a level. My own seeds differ by up to 20 points on one level (L0: 84, 74 and 64).
- **The published numbers are CleanJepa's own, not my reruns.** Three of them (LeWM, LpWM and DINO-WM) come from an earlier version of its evaluation script, with the same tasks and planner settings. I did rerun its LeWM and LpWM recipes with three seeds, and those runs are not in the repository. Their six-level means are 42.2 ± 0.4 and 49.2 ± 5.7, against the published 49.3 and 46.3, and the rerun LpWM is above Small JEPA on L2 and L5. So the ranks in the Results section hold against the published numbers only.
- **Many things differ at once.** Against CleanJepa's LeWM recipe these include the encoder, the predictor, the input size, the number of frames, the latent size, the epochs, the batch size, the learning rate and the SIGReg weight. The section above changes three of them inside Small JEPA. It does not say which difference between Small JEPA and the larger models matters.
- **Grid9 is a small benchmark.** Nothing here says a CNN and an MLP would do as well on a harder one.

## Run it

```bash
git clone https://github.com/pratik-ingle/smallJEPA.git && cd smallJEPA
pip install -r requirements.txt
python -m small_wm.train --level l1 --seed 1 --out runs/l1_s1
python -m small_wm.evaluate --ckpt runs/l1_s1/model.pt --out runs/l1_s1/result.json
```

The level's file is downloaded from the Hugging Face Hub on first use. Change `--level` and the folder name for another level. The settings in this post are flags of the training script: `--epochs 10`, `--pred-hidden 512` and `--sigreg-weight 0.00791`. Training is not bit-reproducible, so a rerun gives numbers near these, not the same ones.

## Credits

Grid9, its simulator, the planner, the evaluation, the SIGReg implementation and the published numbers are [CleanJepa](https://github.com/HappyFox001/CleanJepa)'s. SIGReg is from [LeJEPA](https://arxiv.org/abs/2511.08544), and training a world model end to end with a prediction loss and SIGReg is [LeWM](https://arxiv.org/abs/2603.19312). Nothing in Small JEPA is a new method.

## Citation

If you find this useful, please cite it as:

```bibtex
@misc{ingle2026smalljepa,
  title  = {{Small JEPA: A 4M-Parameter World Model on Grid9}},
  author = {Ingle, Pratik},
  year   = {2026},
  url    = {https://pratik-ingle.github.io/writing/small-jepa/},
  note   = {Blog post}
}
```

Please also cite [CleanJepa](https://github.com/HappyFox001/CleanJepa#citation) and [its post on Grid9](https://happyfox.dev/blog/the-first-exam-for-world-models/#citation), [LeWM](https://arxiv.org/abs/2603.19312) and [LeJEPA](https://arxiv.org/abs/2511.08544).
