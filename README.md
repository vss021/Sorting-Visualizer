# Sorting visualizer

Watch six sorting algorithms rearrange bars step by step in the browser.

**Live:** https://vss021.github.io/Sorting-Visualizer/

## Algorithms

| Algorithm | Average time | Worst time |
| --- | --- | --- |
| Bubble sort | O(n²) | O(n²) |
| Selection sort | O(n²) | O(n²) |
| Insertion sort | O(n²) | O(n²) |
| Merge sort | O(n log n) | O(n log n) |
| Quick sort | O(n log n) | O(n²) |
| Heap sort | O(n log n) | O(n log n) |

## How to use it

1. Set the number of bars and the speed with the sliders.
2. Click **New Array** for new random bars.
3. Choose an algorithm.
4. Click **Stop Sorting** to end early.

## Run it

Download the repo and open `index.html` in a browser. It uses plain HTML, CSS and JavaScript.

Each algorithm has its own file in `algorithms/`. Shared code, such as swapping bars and the controls, is in `sorting.js`.
