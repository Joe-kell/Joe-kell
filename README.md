# Joseph Kelliher

I'm a third-year PhD researcher at the **University of Edinburgh** working on continual reinforcement learning and vision-language-action (VLA) models for robotic manipulation.

[Website](https://joe-kell.github.io/) · [Research](https://joe-kell.github.io/research.html) · [CV](https://joe-kell.github.io/assets/cv.pdf) · [Email](mailto:joeykelliher.professional@gmail.com)

## [Can a robot learn faster by reusing the right skills?](https://joe-kell.github.io/research.html)

[<ins>I first studied how environmental perturbations and non-stationarity affected OpenVLA and Octo in Isaac Lab.</ins>](https://joe-kell.github.io/research.html#projects-heading) When I saw policies fail after changes to their sensor inputs, I wanted to know how readily they could adapt through experience.

When I [reran continual RL experiments on LIBERO](https://github.com/Joe-kell/Project-VLACRL), I measured how often OpenVLA-OFT could solve each task before RL. I then looked at how well the policy generalised to tasks held out of the RL training sequence.

The training time involved led me to explore whether a robot could learn a new skill more quickly by reusing earlier ones. I designed and built a pipeline that trains and stores task-specific LoRA adapters. It estimates how closely earlier tasks resemble a new one, then combines selected adapters to initialise a new LoRA.

In a [preliminary comparison](https://joe-kell.github.io/assets/transfer-results.png), the first recorded non-zero success rate appeared at step 25 with similarity-guided selection and step 50 with uniform sampling. The gap narrowed later in training. The LoRA pipeline is currently private.

## [Tactile inspection and robotic sorting](https://github.com/constancefr/tactile_manipulation)

[Technical overview](./tactile-vision.md)

At the Imperial Robotics Summer School 2026, our team used a DIGIT tactile sensor and an OpenMANIPULATOR-X robot to inspect and sort keys by touch.

![A person hands a key to the robot. The gripper holds it for tactile inspection, then the arm places it on the left sorting pad.](tactile-sorting.gif)

**I was responsible for the computer vision pipeline.** It processes tactile images to detect the edges of raised bands on a key. The team’s sorting system uses the edge count to classify the key.

[Team repository](https://github.com/constancefr/tactile_manipulation) · [OpenCV detector](https://github.com/constancefr/tactile_manipulation/blob/main/classification/detect_tactile_bands.py) · [Example input and output](https://github.com/constancefr/tactile_manipulation/tree/main/refactored_code/sorting_results/20260723_173715_605048_good)  
**Best Project Presentation Prize** · Team award

## Workshop paper

[Knowledge-Conditioned Rapid Adaptation for Lifelong Vision-Language-Action Models](https://joe-kell.github.io/research.html) · CoLLAs 2026 workshop · Non-archival method proposal
