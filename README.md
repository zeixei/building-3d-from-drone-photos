# Building in 3D from drone photos

A small demo that turns 36 drone photos of a building into a 3D point cloud, using COLMAP in Python.

[![3D model of the building](images/model.png)](https://zeixei.github.io/building-3d-from-drone-photos/)

**[Open the 3D model in your browser](https://zeixei.github.io/building-3d-from-drone-photos/)**

The red dots are the places where the drone took the photos. The program found these positions from the photos.

## How it works

1. **Find** points that are easy to recognize, like the corner of a roof.
2. **Match** the same points in the other photos.
3. **Locate** the points and the camera positions in 3D. This gives the sparse model.
4. **Estimate the distance** of almost every pixel, and combine all photos into one dense model.
5. **Draw** the result with Plotly.

## Results

| | |
|---|---|
| Photos placed | 36 of 36 |
| Sparse model | 18,168 points |
| Dense model | 497,310 points |
| Average reprojection error | 0.63 pixels |

The numbers change a little in every run. The error is in pixels, not in meters. I did not measure the real accuracy.

![Sparse and dense model](images/sparse_dense.png)

The road and the grey roof are almost empty in the sparse model, and mostly full in the dense model.

## What I noticed

- **Texture matters.** The tiled roof is full, but the plain red wall has holes. A plain surface looks the same everywhere, so it is hard to match.
- **Walls are weaker than the roof.** For the same area, the walls had about half as many points as the roof. I think this is because the walls are plain and the drone flew above the building. I have not tested which reason matters more.
- **The outer parts are incomplete.** The drone always looked at the building in the middle, so the edges are in fewer photos.

![The red wall with holes](images/red_wall.png)

## Next steps

- Find out how few photos are enough for a good model, because the drone battery is limited.
- Add photos from a lower height and check if the walls get better.
- Compare the model with a reference model to measure the error.

## How to run

1. Open `Building_3D.ipynb` in Google Colab.
2. Choose **Runtime > Change runtime type > T4 GPU**. The dense step needs an NVIDIA GPU.
3. Run the cells from top to bottom. The dense step took about 13 minutes.

**[Open the 3D model in your browser](https://zeixei.github.io/building-3d-from-drone-photos/)** and turn it with the mouse. It shows about 145,000 of the points, so it stays fast. It comes from an earlier run of the same steps.

## Credits

- Photos: "Building" example dataset, courtesy of [PIX4D / pix4d.com](https://www.pix4d.com). The photos are not in this repository. The notebook downloads them from PIX4D.
- 3D reconstruction: [COLMAP](https://colmap.github.io) with pycolmap.
- I used an AI assistant (Claude) to help with the code and to learn the steps.
