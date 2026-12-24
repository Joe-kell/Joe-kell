# Joseph Kelliher

I'm a third-year PhD researcher at the **University of Edinburgh** working on continual reinforcement learning and vision-language-action (VLA) models for robotic manipulation.

[Website](https://joe-kell.github.io/) · [Research](https://joe-kell.github.io/research.html) · [CV](https://joe-kell.github.io/assets/cv.pdf) · [Email](mailto:joeykelliher.professional@gmail.com)

## [Can a robot learn faster by reusing the right skills?](https://joe-kell.github.io/research.html)

My initial research investigated the [robustness of pretrained robotic policies](https://joe-kell.github.io/research.html#projects-heading) under environmental perturbations and non-stationarity.I developed custom simulation environments in Isaac Laband evaluated OpenVLA and Octo under varying conditions. Observing these policies fail under changes to their sensory inputs motivated me to investigate how robotic foundation
models could learn effectively from experience.

While [rerunning continual RL baselines on LIBERO](https://github.com/Joe-kell/Project-VLACRL), I saw how much on-policy training it could take for a VLA model to reach high success rates. Some models struggled on tasks their starting checkpoints had never seen.

These experiments led me to investigate better starting points for new tasks. **I designed and built a pipeline for reusing low-rank adapters (LoRAs).** It trains and saves task-specific adapters, estimates how similar earlier tasks are to a new one, then combines selected adapters to initialise a new LoRA.

In a [preliminary comparison](https://joe-kell.github.io/assets/transfer-results.png), the first non-zero success rate appeared at step 25 with similarity-guided selection and step 50 with uniform sampling. The gap narrowed later in training. The LoRA pipeline is currently private.

## [Tactile inspection and robotic sorting](https://github.com/constancefr/tactile_manipulation)

[Technical overview](./tactile-vision.md)

At the Imperial Robotics Summer School 2026, our team used a DIGIT tactile sensor and an OpenMANIPULATOR-X robot to inspect and sort keys by touch.

![A person hands a key to the robot. The gripper holds it for tactile inspection, then the arm places it on the left sorting pad.](tactile-sorting.gif)

**I was responsible for the computer vision pipeline.** It processes tactile images to detect the edges of raised bands on a key. The team’s sorting system uses the edge count to classify the key.

[Team repository](https://github.com/constancefr/tactile_manipulation) · [OpenCV detector](https://github.com/constancefr/tactile_manipulation/blob/main/classification/detect_tactile_bands.py) · [Example input and output](https://github.com/constancefr/tactile_manipulation/tree/main/refactored_code/sorting_results/20260723_173715_605048_good)  
**Best Project Presentation Prize** · Team award

## Workshop paper

[Knowledge-Conditioned Rapid Adaptation for Lifelong Vision-Language-Action Models](https://joe-kell.github.io/research.html) · CoLLAs 2026 workshop · Non-archival method proposal
