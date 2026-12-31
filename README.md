# Predicting a chaotic double pendulum from video

How far ahead can you predict a double pendulum using nothing but video of it?

**[Watch the demo](pendulum_demo.mp4)** (orange = the prediction, drawn over the real arms)

## What I built

I built a model that watches one second of a swinging double pendulum and predicts how it will keep moving. First, I found the position, angle and speed of each arm from the video frames. Then I used the physics of pendulums to simulate what should happen next. Finally, through trial and error and by training the model on real footage, I got it to predict both calm and chaotic swings.

## What I found

| Type of swing | Recordings tested | Typical time before the prediction is off by 10° |
|---|---|---|
| Calm | 1 | at least 2 seconds (the longest I tested) |
| Chaotic | 7 | about 0.33 seconds (from 0.20 to 0.45) |

These are median results from 147 tests on 8 recordings the model had never seen, with no retraining.

In a simulated chaotic swing, tiny errors grew about 146 times larger in 2 seconds. In a calm one, they grew about 1.5 times.

## What I learned

**Assumptions can break a model.** At first I used the full length of each bar. The physics actually needs the distance from the pivot to the joint, which is shorter. I estimated it as 16.6 cm by measuring pixels. Later, the trained model worked out 17.1 cm from the motion alone, without measuring the bar.

**A model only knows what it was trained on.** My first model did well on calm motion but failed on chaotic motion. After I retrained it on the first 3 seconds of a chaotic recording, its typical prediction on later frames of that recording went from 0.08 to 0.53 seconds.

**One good result is not enough.** Early on, a single test made one version look twice as good as another. Over 42 tests, they were nearly the same. After that, I compared versions using many tests.

## How it works

1. **Track:** find the black and blue arms by color, then turn their positions into angles. Frames where one arm hides the other are skipped.
2. **Find the pivot:** a real arm cannot stretch, so the best pivot is the one that keeps the arm lengths constant.
3. **Simulate:** solve the equations of motion for two hinged bars with friction.
4. **Train:** learn the physics values (turning resistance, gravity and friction) from the first 3 seconds of one chaotic recording.
5. **Predict:** fit the simulation to the 60 frames before the prediction starts, then let it run forward.
6. **Measure chaos:** run two simulations that start 0.001° apart and track how fast they separate.

## Limits and open questions

- The video is only 128 × 128 pixels, so each arm is about 30 pixels long and small tracking errors matter.
- Only one of the 8 new recordings was calm, so the calm result needs more testing.
- Some chaotic recordings were harder to predict than others. Neither error growth nor arm speed explained the difference. I would look at tracking quality next, using higher-resolution video.

## Run it yourself

Open `Double_pendulum_chaos.ipynb` in [Google Colab](https://colab.research.google.com) and choose **Run all**. It downloads the footage (135 MB) and takes roughly 10 minutes.

## Credits

- **Footage:** Boyuan Chen, Kuang Huang, Sunand Raghupathi, Ishaan Chandratreya, Qiang Du and Hod Lipson, [Dataset for the paper titled Discovering State Variables Hidden in Experimental Data](https://doi.org/10.5281/zenodo.6653856) (2022), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). In the demo video, I enlarged the frames and drew the predictions on top.
- **AI help:** I built this with Claude, an AI assistant by Anthropic, which wrote much of the code and guided me through the methods.

Made by Terak Petersen, Michigan State University
