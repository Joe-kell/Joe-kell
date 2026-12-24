# Inspecting keys by touch

**Imperial Robotics Summer School 2026 · Best Project Presentation Prize (team award)**

[Team repository](https://github.com/constancefr/tactile_manipulation) · [Vision code](https://github.com/constancefr/tactile_manipulation/blob/main/classification/detect_tactile_bands.py) · [Sorting workflow](https://github.com/constancefr/tactile_manipulation/tree/main/refactored_code)

Our team used an OpenMANIPULATOR-X robot and a DIGIT tactile sensor to inspect and sort keys. A camera inside the sensor records how the contact surface deforms when the gripper closes on a key. The challenge was to identify raised bands in that contact image.

## My role

I was responsible for the computer vision pipeline that extracts edge information from DIGIT images. I used Claude to generate much of the implementation. I worked on a teammate’s computer, so my contributions to this team project do not appear under my GitHub username in the commit history.

## From contact image to sorting decision

The team’s [OpenCV detector](https://github.com/constancefr/tactile_manipulation/blob/main/classification/detect_tactile_bands.py) compensates for background illumination, enhances local contrast and uses Canny edge detection. A practical problem is that sensor borders can produce long, straight edges that look like features on the key. The pipeline masks the image margins before using a probabilistic Hough transform to find line segments.

The detector reports the number of edges it finds. A separate decision rule in the team’s sorting system converts this count into a label. Separating these steps makes it possible to check whether a wrong decision came from the image processing or the choice of threshold.

## One recorded example

| Stage | What to inspect |
| --- | --- |
| [Raw DIGIT frame](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/digit_raw.png) | The contact image captured during the grasp |
| [Preprocessed frame](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/digit_preprocessed.png) | How the visual signal changes after preprocessing |
| [Annotated detection](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/digit_annotated.png) | Where the detector placed the edges |
| [Recorded decision](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/result.txt) | Four detected edges exceeded the threshold of two. The system assigned the label `good`. |

This example illustrates a single prediction. Estimating accuracy would require comparing predictions against independently labelled keys across repeated grasps.
