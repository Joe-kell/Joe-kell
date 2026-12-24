# Inspecting keys by touch

**Imperial Robotics Summer School 2026 · Best Project Presentation Prize (team award)**

[Team repository](https://github.com/constancefr/tactile_manipulation) · [Vision code](https://github.com/constancefr/tactile_manipulation/blob/main/classification/detect_tactile_bands.py) · [Sorting workflow](https://github.com/constancefr/tactile_manipulation/tree/main/refactored_code)

Our team used an OpenMANIPULATOR-X robot fitted with a DIGIT tactile sensor to inspect and sort keys. As the gripper closed around each key, a camera inside the sensor captured the impression it left on the sensor surface.

## My contribution

I was responsible for the computer vision pipeline. I used OpenCV to identify the edges of raised bands in the tactile images. The team’s sorting system used the number of detected edges to classify each key.

## Detecting the bands

One difficulty was that the borders of the sensor image produced long, straight edges that looked like the bands we wanted to detect. The pipeline masks the image margins to keep those edges out of the count.

It corrects for uneven lighting, enhances local contrast and uses Canny edge detection. A probabilistic Hough transform then identifies line segments in the masked edge map.

## Example from a single grasp

| Stage | What to inspect |
| --- | --- |
| [Raw DIGIT frame](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/digit_raw.png) | The contact image captured during the grasp |
| [Preprocessed frame](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/digit_preprocessed.png) | How the visual signal changes after preprocessing |
| [Annotated detection](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/digit_annotated.png) | Where the detector placed the edges |
| [Recorded decision](https://github.com/constancefr/tactile_manipulation/blob/main/refactored_code/sorting_results/20260723_173715_605048_good/result.txt) | Four detected edges exceeded the threshold of two. The system assigned the label `good`. |
